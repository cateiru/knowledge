# React Router の SPA で、開発サーバーでは出ずに本番のビルドでだけ起きる違い

2026年12月に、Next.js のアプリを React Router 8.5.5 の SPA（framework mode、`ssr: false`、Vite 8.4）に移したときに確かめた内容。CI の E2E と画像の比較（VRT）を開発サーバーで動かしていたため、CI がすべて通ったまま、本番のビルドでだけ見た目が変わるところだった。

## CSS の順番が変わり、`className` での上書きが効かない

部品に渡した `className` で余白や大きさを上書きしているとき、CSS Modules では詳細度が同じなので、後に書かれたほうが勝つ。開発サーバーは読み込んだ順（部品 → 画面）に並ぶが、本番では次の 2 つの理由で逆になった。

- 画面ごとに CSS を分ける既定の設定（`cssCodeSplit: true`）では、React Router が画面の CSS を、部品の CSS より先に読み込む
- `cssCodeSplit: false` で 1 つのファイルにまとめても、JavaScript のファイルの分け方によって、順番が入れ替わるものが残る

CSS を 1 つのファイルにまとめたうえで、CSS のモジュールも 1 つのまとまりにすると、開発サーバーと同じ順番になった。

```ts
build: {
  cssCodeSplit: false,
  rolldownOptions: {
    output: { codeSplitting: { groups: [{ name: "css", test: /\.css$/ }] } },
  },
},
```

100 画面ほどのアプリで、CSS は gzip 後 27KB、最初に読む JavaScript は 9KB 増えた。画面ごとに分ける利点より、順番が決まることを選んだ。

## `composes: … from` で取り込む CSS が、取り込む側ごとに写される

上の対処で順番をそろえても、`composes: button from "./Button.module.css"` のように別のファイルから取り込むクラスだけは、上書きが効かないことがあった。Vite は、取り込む側の CSS ごとに、取り込まれる CSS を写す。同じクラスの写しがファイルのあちこちに入り、最後の写しが、それより前にある画面からの上書きを打ち消す。詳細度が同じなので、後に書かれたほうが勝つ。開発サーバーでは正しい見た目だったため、本番の形で撮った画像の比較で見つかった。

写しを捨てて、取り込まれる CSS を 1 つのモジュールとして先に読み込ませる、小さな Vite のプラグインで直した。

- 1 つ目のプラグイン（`enforce: "pre"`）で、元の CSS から `composes: … from "…"` のファイルを集める
- PostCSS のプラグインの `OnceExit` で、`node.source.input.file` が自分のファイルと違う `.module.css` の規則を消す。CSS Modules の処理が写しを入れるのも `OnceExit` なので、それより早い段階では、まだ写しがない
- 2 つ目のプラグイン（`enforce: "post"`）で、CSS から作られた JavaScript の先頭に、集めたファイルの `import` を足す
- 2 つ目のプラグインは `moduleSideEffects: "no-treeshake"` を返す。付けないと、値を使わない `import` だけの CSS Modules が捨てられ、ほかの部品の CSS が消えた

`css.postcss` をプラグインから指定すると、`postcss.config.*` は読まれなくなる。そこに書いていたもの（autoprefixer など）も並べて指定する。

## どの URL でも同じ HTML なので、属性の違いが残る

SPA の HTML は、ビルドのときに `/` として描いたもの。開発サーバーは URL ごとに描くため、同じにならない。

最初の描画で、URL や `localStorage` によって属性（`aria-busy`・`data-*` など）を変えると、React は HTML の属性を直さずに残す。本番のビルドでは警告も出ない。中身（子要素）が違うときは作り直されるので気づきやすいが、属性だけの違いは気づきにくい。

対処は、最初の描画では HTML と同じ値にし、動き出してから変えること（`useSyncExternalStore` で「動き出したか」を返す hook を作った）。

## `<head>` のスクリプトは、`<Links />` より後に置く

CSS が効いた状態で幅などを測るスクリプトは、`<Links />`（スタイルシート）の後に置く。Next.js では CSS が前に出ていたので、置き場所を気にしなくても動いていた。前に置くと、`scrollbar-gutter` が効く前に測って、いつも 0 になった。この違いは開発サーバーでも出る。

## JavaScript を読まないページでは、「動き出してから出す」ものが出ない

オフライン用のページなど、`<Scripts />` を外したページでは、動き出してから出す部品（ヘッダーのリンクなど）が出ないままになる。そのページだけ、最初から出す。

## CI は本番のビルドで動かす

上のうち 2 つは、開発サーバーで動かす限り見つからない。CI の E2E と VRT は、ビルドしてから配信するサーバー（Cloudflare なら `react-router build && wrangler dev`）に向けることにした。VRT は、開発サーバーより速く終わった（同じ PC で 5.3 分が 3〜3.5 分）。

本番と同じ Worker で動かすと、開発サーバーでは効かなかった仕組みも効く。1 人のユーザーで続けて操作する E2E は、API のレート制限に届いて落ちた。本番のコードに「制限を外す」設定を足す代わりに、`wrangler.toml` からレート制限のバインディングだけを除いた写しを作り、`wrangler dev --config` に渡した（バインディングがなければ制限しない作りにしてあることが前提）。
