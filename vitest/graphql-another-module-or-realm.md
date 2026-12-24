# Vitest で「Cannot use GraphQLObjectType from another module or realm」になる

2026年12月に、Vitest 5・graphql 17.1・Pothos・GraphQL Yoga の組み合わせで確かめた。

## 原因

`graphql` が 2 回読み込まれていた。`package.json` の `exports` から、Vitest が処理するテスト対象のコードは `development` 向けの
ファイルを、Node.js が読み込む `node_modules` のライブラリ（Pothos・Yoga）は通常のファイルを選ぶ。
入っている `graphql` が 1 つだけでも起きる。

## 対処

`graphql` をそのままの名前で import したときだけ、1 つのファイルへ向ける。Node.js が選ぶほうのファイルに揃える。文字列の alias は `graphql/...` や先頭が同じ名前にも
当たるため、正規表現で書く。

```ts
export default defineConfig({
  resolve: {
    alias: [
      {
        find: /^graphql$/,
        replacement: path.resolve(import.meta.dirname, "node_modules/graphql/index.mjs"),
      },
    ],
  },
});
```
