# GraphQL Code Generator で、画面に要るクエリだけをブラウザに送る

2026年12月に、`@graphql-codegen/cli` 8.0 で確かめた。クライアントは小さな `fetch` の関数で、クエリは構文木ではなく文字列で持つ
（`documentMode: "string"`）。

## client-preset で困ったこと

`client-preset` は、すべてのクエリを 1 つのファイルに書き出す。`graphql()` 関数はその一覧を実行時に引くため、どのページにも
すべてのクエリが入る。`XxxDocument` を直接 import しても、`new TypedDocumentString(...)` が副作用のあるコードとして残る。
`pureMagicComment: true` を付けても、文字列の場合は `/*#__PURE__*/` が付かなかった。

## 対処

`near-operation-file` プリセットで、`.graphql` ファイルの隣に生成する。

```ts
const config: CodegenConfig = {
  schema: "schema.graphql",
  documents: "src/**/*.graphql",
  generates: {
    "src/": {
      preset: "near-operation-file",
      presetConfig: { extension: ".generated.ts" },
      plugins: ["typescript-operations", "typed-document-node"],
      config: { documentMode: "string", enumsAsTypes: true, strictScalars: true },
    },
  },
};
```

- `baseTypesPath` は書かない。書くと別の型のファイルを参照する形になる。書かなければ、使う enum と入力の型が同じファイルに入る
- `TypedDocumentString` のクラスがファイルごとに作られ、`private` を持つため互いに代入できない。受け取る側の型は、
  `@graphql-typed-document-node/core` の `DocumentTypeDecoration<Data, Variables>` にする
- `graphql-codegen --check` は、生成し直すと変わるファイルがあれば終了コード 1 になる。CI で作り忘れを見つけられる
