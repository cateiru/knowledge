# OpenNext（Cloudflare Workers）の Worker で onRequestError を使う

Next.js の `instrumentation.ts` の `onRequestError` で、サーバーで起きた例外を 1 か所で受け取る方法。Next.js 16.5 と `@opennextjs/cloudflare` 1.20 でビルドした Worker を `wrangler dev` で動かして、2026年12月に確かめた。

## なぜ要るか

ページを途中まで返した後（`Suspense` の中など）に例外が起きると、応答のステータスは 200 のままになる。5xx の応答を数えるだけの監視では気づけない。`onRequestError` はこの場合も呼ばれる。

## 書き方

```ts
// src/instrumentation.ts
import type { Instrumentation } from "next";

export const onRequestError: Instrumentation.onRequestError = (
  error,
  _request,
  { routePath, routeType },
) => {
  const digest =
    error instanceof Error && "digest" in error ? error.digest : undefined;
  console.error({
    event: "app.request_error",
    errorName: error instanceof Error ? error.name : typeof error,
    routePath,
    routeType,
    ...(typeof digest === "string" ? { digest } : {}),
  });
};
```

OpenNext の設定は要らない。OpenNext がビルドのときに、Next.js が `instrumentation.js` を実行時に探す処理を、静的な `require` に置き換える。

## 外部のサービスに送るときの項目

- `routePath` は `/items/[itemId]` のようなルートの形で、実際の ID を含まない。第 2 引数の `request.path` には実際の ID とクエリが、`request.headers` には Cookie が入るので、送らない。
- `digest` は `error.tsx` に渡る `digest` と同じ値。エラーの画面に表示しておくと、問い合わせからログを探せる。ページの表示の例外には付いていたが、Route Handler の例外には付いていなかった。
- 例外のメッセージには SQL のパラメーターなどが入りうる（Drizzle の `Failed query: ... params: ...` など）。メッセージは送らず、例外の名前だけにした。
- Drizzle の `DrizzleQueryError` は `name` を設定していないので、`error.name` は `Error` になる。クラス名（`constructor.name`）はビルドで短くされるため使えない。

例外そのものは Next.js が `console.error` で出すので、`onRequestError` の中で出し直さなくてよい。

## 確かめたもの

- 呼ばれた：ページの表示の例外（応答が 500 のもの・途中まで返して 200 のもの）、Route Handler の例外
- 確かめていない：Server Action、Edge ランタイムの `middleware.ts`（OpenNext では別にまとめられる）
