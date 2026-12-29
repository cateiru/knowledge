# GraphiQL を、CDN を使わずに自分のサイトから配信する

2026年12月に、`graphql-yoga` 6.2・`@graphql-yoga/graphiql` 5.0・Vite で確かめた。

GraphQL Yoga の組み込みの GraphiQL は、スクリプトを外部の CDN（unpkg）から読む。ログインのあるアプリと同じオリジンで本番に
置くと、CDN の中身が差し替えられたときに、ログイン中の人として何でもできてしまう。

## 配信のしかた

`@graphql-yoga/graphiql` のパッケージに、React とエディター（Monaco）まで取り込んだファイルが入っている。ビルドのときに
静的なファイルとして写し、HTML は自分で書く。使うのは次の 5 つ。

- `dist/graphiql.css`・`dist/yoga-graphiql.umd.js`
- `dist/monacoeditorwork/` の `editor`・`graphql`・`json` のワーカー（`graphql.worker..bundle.js` は、点が 2 つ続く名前）

アプリのバンドルには入れない。JS だけで 5 MB ほどあり、CSS を 1 つにまとめる設定（`cssCodeSplit: false`）だと、開かない人にも
CSS が届く。

ワーカーの URL は、スクリプトより前に決める。決めないと、色付けと補完が動かない。

```js
self.MonacoEnvironment = {
  globalAPI: false,
  getWorkerUrl: (_id, label) =>
    `/graphiql/${label === "json" || label === "graphql" ? label : "editor"}.worker.js`,
};
```

## トークンを保存させない

GraphiQL は、Headers に書いた内容を `localStorage` に残すことがある。API トークンを入れてもらう画面では、
`shouldPersistHeaders: false` を付ける。付けた後、`localStorage` にトークンが残らないことを E2E で確かめた。

Cookie でログインしているアプリなら、`fetcher` に `credentials: "omit"` を付ける。付けないと、トークンで試しているつもりで、
ログイン中の人として動いていても気づけない。

## CSP

`script-src` は `'self'` と nonce だけで動いた。Monaco が `<style>` と要素の style を書き換えるため、`style-src` には
`'unsafe-inline'` が要る。フォントとアイコンのために、`font-src`・`img-src` に `data:` を足す。

## 使わない依存を入れない

このパッケージは、取り込み済みの React や Monaco を `dependencies` にも書いている。配信するファイルを写すだけなら要らないので、
pnpm の `overrides` で外せる。140 個ほど増えるところが、1 個で済んだ。

```yaml
overrides:
  "@graphql-yoga/graphiql>react": "-"
  "@graphql-yoga/graphiql>graphiql": "-"
```

版を上げて依存が増えたら、ここにも足す。

## スキーマはトークンなしで読ませる

公開してよいスキーマなら、イントロスペクションの結果を JSON で配信し、`fetcher` で `operationName` が `IntrospectionQuery` の
ときだけそれを返す。トークンを入れる前から、補完と説明が使える。

`introspectionFromSchema` の結果を GraphiQL の問い合わせの結果と比べるときは、オプションをそろえないと差が出る
（`experimentalDirectiveDeprecation: true` が要った）。

## VRT で撮るとき

エディターの文字は、表示された後に色が付く。文字が出ただけで撮ると、6 回のうち 5 回は色が付く前、
1 回は付いた後の画像になった。コメントの文字の色（`toHaveCSS("color", ...)`）を待つと、10 回とも同じ画像になった。上下のエディターで別々に色が付くため、両方を待つ。

型の一覧（Docs）は開かないで撮る。スキーマに型を足すたびに差分になる。
