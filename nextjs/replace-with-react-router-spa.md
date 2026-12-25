# ログインが必要なアプリの画面を静的に配信するとき、Next.js の代わりを選ぶ

画面のデータをすべてブラウザから API（GraphQL）で読む形にすると、HTML に利用者のデータが入らず、静的に配信できる。そのときに Next.js を使い続けるか、Astro や SPA に替えるかを、2026年12月に調べて試した。

## 結論

ログインの後に使うアプリの画面は、React Router の SPA（framework mode、`ssr: false`）が合う。検索エンジンに読ませるページは、同じ React Router の `prerender` でビルド時に HTML にする。Astro は、紹介ページのような読むだけのサイトに向く。

| | Next.js の `output: "export"` | Astro の静的出力 | React Router の SPA |
| --- | --- | --- | --- |
| ビルド時に値がわからない URL（`/items/[id]`） | 非対応 | 非対応（`getStaticPaths` が要る） | 1 つの HTML で受けられる |
| 画面をまたぐ、メモリー上のキャッシュ | 残る | 既定では移動のたびに全体を読み直す | 残る |
| React の context | 使える | 島の間では共有できない | 使える |

## TanStack Start との違い

TanStack Start（1.170.1）でも、SPA モード（`spa.enabled`）と一部のページの書き出し（`pages` の `prerender`）を併用できた。SPA の HTML は `_shell.html` に、書き出したページは中身入りの HTML になる。

ただし、React の `<ViewTransition>` を使っているアプリでは注意する。React 19.3.1 の最小のアプリで、リンクから 3 回移ったときに `document.startViewTransition` が呼ばれた回数を数えた。

- React Router 8.5.5：3 回
- TanStack Router 1.171.0：0 回。`<ViewTransition>` を root に置いても、各ルートの中に置いても同じだった
- TanStack Router の `defaultViewTransition: true`：3 回。ブラウザの API を直接呼ぶ仕組みで、React の `<ViewTransition>` とは別のもの

## 画面のコードを変えずに試す

本体を書き換える前に、リポジトリの写しで試せる。`next/navigation` と `next/link` を、Vite の `resolve.alias` で自作の部品に差し替える。

```ts
resolve: {
  alias: [
    { find: "next/navigation", replacement: r("./spa/shims/navigation.ts") },
    { find: "next/link", replacement: r("./spa/shims/link.tsx") },
    { find: /^@\//, replacement: r("./src/") },
  ],
},
```

- `useRouter` は `useNavigate`・`useRevalidator` で作れる
- `notFound()` は専用の例外を投げ、root の `ErrorBoundary` で見分ける。描画中に `data(null, { status: 404 })` を投げると、`isRouteErrorResponse` では見分けられなかった
- 一覧・ページ送り・追加・編集・404・未ログインの移動が、差し替えだけで動いた

## サーバー側に残った Next.js

`next/server` の `after` を 1 か所で読み込んでいるだけで、Next.js の外の Worker は `__dirname is not defined` で起動しなかった。`wrangler deploy --dry-run` は通るため、`wrangler dev` で起動するまで気づけない。

## ログイン中のユーザーの読み方

- 共通のレイアウトで「ログイン中のユーザー」を API から読む。画面のデータは、それを待たずに並べて読む。認可は API のサーバーが毎回行うため、待つ必要がない
- ログインしているかを示す、JavaScript から読める Cookie は足さなくてよい。セッションの失効とずれ、扱いを決めることが増える
- HTML が `no-store` でなくなると、ログアウトの後の「戻る」で前の画面が復元されやすくなる（bfcache）。`pageshow` でもログイン中のユーザーを確かめる

## 見た目の設定の Cookie

サーバーで `<html>` に付けていたテーマなどは、静的な HTML では `<head>` のスクリプトで付ける。Cookie が `HttpOnly` だとスクリプトから読めず、JavaScript から上書きもできない。切り替えの前から、サーバーで `HttpOnly` なしに付け直しておく。

## 参考

- [React Router: Single Page App (SPA)](https://reactrouter.com/how-to/spa)
- [React Router: Pre-Rendering](https://reactrouter.com/how-to/pre-rendering)
- [Next.js: Static Exports](https://nextjs.org/docs/app/guides/static-exports)
- [Astro: Share state between islands](https://docs.astro.build/en/recipes/sharing-state-islands/)
