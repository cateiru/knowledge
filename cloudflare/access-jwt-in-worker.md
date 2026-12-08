# Cloudflare Access で守った Worker で、操作した人を JWT から読む

アプリ内では認証せず Cloudflare Access で守っている Worker（管理画面など）で、監査ログに「誰が操作したか」を残すために、Access が付ける JWT を jose で確かめた方法。2026年12月に実装した。

jose で作った鍵での単体テストまでは確かめたが、この時点では本物の Access の JWT では確かめていない。

## 使うヘッダー

Access を通ったリクエストには、次の 2 つのヘッダーが付く。

- `Cf-Access-Jwt-Assertion`：認証した人の JWT（署名付き）
- `Cf-Access-Authenticated-User-Email`：認証した人のメールアドレス（署名なし）

メールアドレスのヘッダーは使わない。Access の設定の不備などで Access を通らずにリクエストが届いたとき、誰でも好きな値を付けられるため。JWT を確かめて、その `email` を使う。

## 確かめること

- 署名：チームの公開鍵（`https://<team>.cloudflareaccess.com/cdn-cgi/access/certs`）で確かめる。アルゴリズムは RS256 に限る。
- 発行者（`iss`）：`https://<team>.cloudflareaccess.com`。ここを固定しないと、別のチームで発行した JWT を通してしまう。
- 宛先（`aud`）：その Worker を守る Access のアプリケーションの AUD タグ。同じチームのほかのアプリケーション向けの JWT を通さないため。
- 期限（`exp`）：必須にする。

Worker を守るアプリケーションが複数あることに注意する。カスタムドメインの Self-hosted アプリケーションと、プレビューやバージョンの URL（workers.dev）を守る Worker 単位の Access では AUD が違う。バージョンの URL は本番のバインディングを使うので、両方の AUD を受け付けるようにした（カンマ区切りの環境変数にした）。

サービストークンで認証したときの JWT は `email` の代わりに `common_name`（サービストークンの Client ID）を持つ。

```ts
import { createRemoteJWKSet, jwtVerify } from "jose";

const issuer = "https://<team>.cloudflareaccess.com";
const jwks = createRemoteJWKSet(new URL("/cdn-cgi/access/certs", issuer), {
  timeoutDuration: 3_000,
});

const { payload } = await jwtVerify(token, jwks, {
  issuer,
  audience: ["<self-hosted-app-aud>", "<worker-access-aud>"],
  algorithms: ["RS256"],
  requiredClaims: ["exp"],
  clockTolerance: 60,
});
const email = typeof payload.email === "string" ? payload.email : null;
const serviceToken = typeof payload.common_name === "string" ? payload.common_name : null;
```

`createRemoteJWKSet` の戻り値は、アイソレートが再利用される間使い回すため、モジュールのスコープでキャッシュする（jose が鍵をキャッシュする）。

## 値の調べ方

Cloudflare CLI（`cf`）で読める。

```sh
# チームのドメイン（auth_domain）
cf zero-trust organizations list

# アプリケーションの名前・ドメイン・AUD
cf zero-trust access applications list | jq -r '.[] | "\(.name)\t\(.domain)\t\(.aud)"'
```

Worker 単位の Access で作られたアプリケーションは `domain` が `null` だった。

## 確かめられなかったときの扱い

監査ログのためなので、確かめられなくてもリクエストは断らず（通すかどうかは Access が決める）、操作した人を `null` にして理由を残した。理由は次のように分けた。

- 設定（チームのドメイン・AUD）がない：ローカルの開発など
- JWT が付いていない：Access を通っていない
- JWT が誤っている：署名・発行者・宛先・期限の誤り。jose のエラーの `code`（`ERR_JWT_CLAIM_VALIDATION_FAILED`・`ERR_JWT_EXPIRED` など）も残す
- 公開鍵を取得できない：jose の `JWKSTimeout`・`JWKSInvalid`、200 以外の応答（jose は汎用の `JOSEError`、`code` は `ERR_JOSE_GENERIC` を投げる）、通信の失敗（jose のエラーではない `TypeError` などがそのまま出る）

本番で、操作した人が `null` のまま成功した操作があれば、Access を通らずに操作されたおそれがあるので調べる。

## Hono での監査ログのミドルウェア

書き込み（GET・HEAD 以外）を包むミドルウェアで、ハンドラーが `c.set` で入れた操作の種類と対象を、応答のステータスと一緒に 1 件出した。

- ほかのサイトからの送信（`Origin` の確認）で断ったものも残すため、その確認より前に置いた。
- JWT の確認は `await next()` の前に始め、終わったあとに待つ。公開鍵の取得と処理を並べられる。確認の関数は例外を投げないようにしておく。
- ハンドラーの中で例外が起きても、Hono は捕まえて 500 の応答にするので、ミドルウェアの `await next()` は例外を投げずに戻り、`c.res.status` が 500 になる。
- 再送でも 2xx を返す操作（完了済みの完了など）があるので、ステータスとは別に結果を残した。

## テスト

jose の `generateKeyPair`・`exportJWK`・`createLocalJWKSet`・`SignJWT` で、テストの中で鍵と JWT を作った。公開鍵を取る関数を差し替えられるようにしておくと、ネットワークなしで確かめられる。

```ts
const { privateKey, publicKey } = await generateKeyPair("RS256");
const jwks = createLocalJWKSet({
  keys: [{ ...(await exportJWK(publicKey)), kid: "k1", alg: "RS256" }],
});
const token = await new SignJWT({ email: "user@example.com" })
  .setProtectedHeader({ alg: "RS256", kid: "k1" })
  .setIssuer("https://<team>.cloudflareaccess.com")
  .setAudience("<aud>")
  .setExpirationTime("10m")
  .sign(privateKey);
```
