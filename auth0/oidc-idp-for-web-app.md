# Auth0 を Web アプリのログイン（OIDC の IdP）にする

自前の Web アプリ（Next.js on Cloudflare Workers）のログインを、Cloudflare Access の SaaS OIDC アプリから Auth0 に切り替えたときのメモ（2026年12月）。
Auth0 の設定は Auth0 CLI で作り、あとから OpenTofu に取り込んだ（[既存の Auth0 の設定を OpenTofu に取り込む](opentofu-import-existing-tenant.md)）。

## 構成

- アプリケーションは Regular Web Application。認可コードフロー + PKCE で、トークンエンドポイントの認証は `client_secret_post`
- discovery の URL は `https://<tenant>.<region>.auth0.com/.well-known/openid-configuration`。アプリの環境変数にはドメインだけを入れ、URL はコードで組み立てた
- ログイン画面は New Universal Login の Identifier First（先にメールアドレスだけを聞く）
- 接続は 3 つ
  - データベース（`Username-Password-Authentication`）：メールアドレスとパスワード、パスキー
  - `google-oauth2`
  - パスワードレスの `email`：メールに届く 6 桁のコード
- 本番用と、ローカル開発（`http://localhost:3000`）用のアプリケーションを分けた。本番のアプリケーションの Callback URL・Logout URL に `localhost` を入れないため

## Auth0 CLI で設定する

Auth0 CLI はエージェントから使うと JSON で出力する。Management API の任意のエンドポイントは `auth0 api` で呼べる。

```sh
auth0 login
auth0 api get "connections?strategy=auth0"
auth0 api patch "connections/<connection-id>" --data @options.json
```

`auth0 login` は device flow で、既定で要求する権限にクライアント・接続・テナントの設定・ログイン画面・攻撃の対策・メールの送信とテンプレートの読み書きが入っている。
ほかの API（トリガーなど）を使うときは `auth0 login --scopes read:triggers,update:triggers` のように足す。

`auth0 api delete` は確認を求めるため、エージェントから呼ぶときは `--force` を付ける。

## ハマりどころ

### メールのコードは、データベースの接続とは別の接続にする

データベースの接続でパスワード・パスキーと一緒にメールの OTP を使う機能は、Early Access だった。2026年12月時点のテナントで有効にしようとすると、400 で拒否された。

```text
OTP authentication methods feature is not supported for this connection
```

そのため、パスワードレスの `email` 接続を別に作り、アプリのボタンから `/authorize` に `connection=email` を付けて直接開いた。

### パスキーはパスワードのあるデータベースの接続にしか作れない

パスキーだけの接続にはできず、データベースの接続でパスワードと一緒に有効にした。ログイン後に「パスキーを作成」を勧める画面が出る（「パスキーなしで続行」で飛ばせる）。

`/authorize` に `login_hint` を渡すと、ログイン画面に「パスキーを使用して続行する」が出なくなった。メールアドレスを先に入れておく使い方はやめた。

### `email_verified` が `true` でなければログインさせない

だれでも登録できるようにすると、他人のメールアドレスでパスワードの接続に登録できる。アプリのユーザーをメールアドレスで結びつけているなら、確認前のメールアドレスでログインさせると乗っ取りになる。
ID トークンの `email_verified` が真偽値の `true` のときだけ通し、文字列の `"true"` や項目なしも拒否した。拒否したときは、確認のメールのリンクを開くよう案内する。

### ログアウトは `/v2/logout` を使う

アプリのセッションを消すだけだと、Auth0 のセッションが残る。次にログインのボタンを押すと同じアカウントで自動的にログインしてしまい、別のアカウントに切り替えられない。

```text
https://<tenant>.<region>.auth0.com/v2/logout?client_id=<client-id>&returnTo=<url-encoded-return-url>
```

`returnTo` はアプリケーションの Allowed Logout URLs に登録したものでなければ 400 になる。
`/oidc/logout` は、`id_token_hint` を渡さないと確認の画面を出す。ID トークンを保存しないアプリでは `/v2/logout` のほうが使いやすい。

### 無料プランでできないこと

2026年12月時点の料金表（<https://auth0.com/pricing>）では、無料プランは次の対象外。

- メールの文面の変更（料金表の「Email Workflow」）。Auth0 の担当者もコミュニティで「文面の変更には有料プランが必要」と答えている
- 漏えいしたパスワードの検出（Professional から）
- パスワードの規則のうち、辞書・プロフィールの値を使った検査（API で有効にしようとすると `password-advanced-options` の 403）
- メールのテンプレートの `resultUrl`（Enterprise だけ。403）

新しいテナントは、しばらく有料の機能を試せる期間になっている。この間は、日本語のテンプレートの作成や漏えいしたパスワードの検出の有効化が API で通った。期間が終わると効かなくなる見込み（まだ確かめていない）。

### 組み込みのメールの送信はテスト用

Auth0 の組み込みの送信は、差出人が `no-reply@auth0user.net`、テナント全体で毎分 10 通まで、作ったテンプレートも使われない。本番では自前の SMTP を設定する（[Cloudflare Email Service の SMTP から Auth0 のメールを送る](../cloudflare/email-service-smtp-for-auth0.md)）。

## ローカルで確かめる

ローカル開発用のアプリケーションの値を dev サーバーの環境変数に入れ、Playwright でログイン画面を操作して確かめた。

- 確認済みのテストユーザーと未確認のテストユーザーを Management API で作り、前者はログインでき、後者は確認を促す画面に戻ることを確かめた
- パスキーを勧める画面は「パスキーなしで続行」を押して進める
- ログアウトのあと、もう一度ログインのボタンを押すと、自動でログインせずに Auth0 のログイン画面が出ることを確かめた
- 確かめ終わったら、テストユーザーを Auth0 とアプリの DB の両方から消し、環境変数を元に戻す
