# 今ある TypeScript のアプリに、GraphQL Yoga と Pothos で GraphQL を足す

Server Action と D1（Drizzle）で動いている Next.js のアプリに、業務のコードを書き直さずに GraphQL の入口を足せるかを試した記録。2026年12月に、graphql 17.1.0、GraphQL Yoga 6.2.0、Pothos 4.18.1、Next.js 16.5.1、OpenNext、wrangler 4.175.0 を使い、手元で確かめた。Cloudflare 上にはデプロイしていない。

## 分かったこと

- 次の 3 通りのどれでも、同じスキーマがそのまま動いた。`graphql` パッケージが二重に読み込まれるエラーも出なかった
  - `next dev` の Route Handler
  - OpenNext でビルドしたものの Route Handler
  - Next.js を含まない、単独の Worker
- Server Action から呼んでいる保存の処理と zod スキーマを、GraphQL の resolver からそのまま呼べた。保存の処理が、画面の都合（`FormData`・`redirect`・`cookies()`）と分かれていることが条件
- `getCloudflareContext()` は Next.js の外では使えない。D1 を引数で受け取れるようにしておくと、単独の Worker に移すときに困らない

Pothos は TypeScript のコードからスキーマを作る。Drizzle の行の型を `builder.objectRef<Row>("Name")` に渡せるので、型を書き直さずに済む。

## Route Handler に置く

```ts
import { getCloudflareContext } from "@opennextjs/cloudflare";

export const dynamic = "force-dynamic";

const handler = (request: Request) =>
  yoga.fetch(request, { env: getCloudflareContext().env });

export { handler as GET, handler as POST };
```

middleware でログインを確かめている場合は、このパスを対象から外し、GraphQL の側で確かめる。外さないと、`Authorization` ヘッダーで呼ぶスマホアプリが、Cookie がないために 401 になる。

## 既定のまま使わないほうがよい設定

- **CORS**：既定では、リクエストの `Origin` をそのまま `Access-Control-Allow-Origin` に入れ、`Access-Control-Allow-Credentials: true` も返す。Cookie で認証するなら `cors: false` にする
- **ログ**：既定で、リクエストごとのログを `console` に出す。ログを外部に送っている場合は、出し方をアプリの決まりに合わせる

`Content-Type: text/plain` の POST は、既定で 415 になる。

## 親ごとの一覧は dataloader でまとめる

`@pothos/plugin-dataloader` の `t.loadableList` を使うと、親の ID の一覧を 1 回の問い合わせにまとめられる。親 5 件とその子の一覧の読み取りが、セッションの確認を含めて D1 への往復 3 回で済んだ。

まとめて読む関数は `inArray` に ID を渡すため、[バインドパラメーターの上限（100 個）](d1-bound-parameter-limit.md)に気を付ける。

## 大きさ

GraphQL だけの Worker（Drizzle・zod を含む）は 1.9 MB だった。
