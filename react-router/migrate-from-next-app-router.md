# Next.js の App Router から React Router の SPA に移すときの進め方とハマりどころ

2026年12月に、100 画面ほどのアプリを Next.js（OpenNext、Cloudflare Workers）から React Router 8.5.5 の SPA（framework mode、`ssr: false`）に移して確かめた内容。画面のデータは、先にすべてブラウザから API で読む形にしてあった。本番だけで起きる違いは [React Router の SPA で、開発サーバーでは出ずに本番のビルドでだけ起きる違い](spa-dev-and-production-differences.md) に分けた。

## 切り替えを小さくする

- 先に、`next/navigation`・`next/link` を使う所を、自作のモジュール 1 か所からの import に置き換えておく。切り替えるときは、その中身だけを差し替えれば済む
- API・画像の配信・ログインなどの Route Handler と middleware は、先に Next.js の外（Hono など）へ移しておく。画面だけが残った状態で切り替える
- `page.tsx` の置き場所と名前は変えず、`routes.ts` でディレクトリから URL を作る。React Router の決まり（`items.$id.tsx` など）に合わせて動かすと、すべての画面の履歴が追いにくくなる

## ハマりどころ

- `@cloudflare/vite-plugin` は、React Router の SPA モードに対応していなかった。開発サーバーで API を動かすには、Vite のプラグインの `configureServer` で、`getPlatformProxy()` から受け取ったバインディングを Hono のアプリに渡した
- root の `ErrorBoundary` で受けると `<html>` から作り直され、`<head>` のスクリプトが付けた属性（テーマなど）が外れる。すべてのページの親になるルートを 1 つ作り、そこで受けると残る
- URL は、画面が切り替わるより少し（20ms ほど）早く変わる。E2E で URL を確かめた直後に、前のページにもある見出しやリンクを読むと、前のページを読む。移った先にしかないものを待つ
- 戻る・進むも、React の非同期の更新になる。`<ViewTransition>` の動きを、移り方の種類（`addTransitionType`）で分けないと、iOS の端からのスワイプで動きが二重になる
- 開いた URL の代わりのページへすぐ移すとき（トップから一覧へ、など）は、動きを付けない。動いているあいだはページの中身が手前に出て、同時に開いたモーダルが隠れる
- Vite の開発サーバーは、依存を途中で見つけるとページを読み直す。E2E が途中で落ちるときは、`optimizeDeps.entries` に画面のファイルを並べて、最初にすべて見つけさせる
- デプロイで消えた JavaScript を読めなかったときは、ページごと読み直して復旧させる

## リンクの先読み

`Link` の `prefetch` で、移る先の画面の JavaScript を先に読める。`clientLoader` や画面の中で読むデータは、先読みの対象にならない。

遅延 150ms・8Mbps（CDP で制限、スマートフォンの大きさ）で、はじめて開く一覧へ移るまでの時間を測った。手元の `wrangler dev` での 5 回の中央値。

| `prefetch` | 一覧が出るまで | リンクの多い画面で最初に読む JavaScript |
| --- | --- | --- |
| `none` | 1,381ms | 49 個・426KB |
| `intent` | 1,253ms | 49 個・426KB |
| `viewport` | 397ms | 110 個・593KB |

`intent` は、触れてから 100ms 待って読み始めるため、押すだけの操作ではあまり縮まなかった。ファイル名にハッシュが付いていて長くキャッシュできるなら、`viewport` で増える通信は、はじめて開いたときとデプロイの後だけになる。

`viewport` は `IntersectionObserver` を使う。jsdom にはないため、テストの準備で何もしないものを入れておく。
