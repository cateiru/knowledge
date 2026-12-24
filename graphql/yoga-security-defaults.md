# GraphQL Yoga を Cookie 認証のアプリに置くときに、変えておく既定の動き

2026年12月に、`graphql-yoga` 6.2 で確かめた。

| 既定の動き | 困ること | 対処 |
| --- | --- | --- |
| どの Origin にも、Cookie 付きの読み取りを許可する CORS ヘッダーを返す | 別のサイトが、ログイン中の人のデータを読める | `cors: false` |
| `GET ?query=...` でもクエリを実行する | URL を開かせるだけで実行でき、アクセスログにも中身が残る | Yoga に渡す前に、POST 以外を 405 にする |
| `console` にログを出す | 利用者の入力が混ざりうる。ログの形も選べない | `logging: false` にし、`maskError` の中で自分のログ関数を呼ぶ |

## logging に自分の関数を渡せなかった

`logging: { debug, info, warn, error }` を渡すと、`serverContext.log.child is not a function` ですべてのリクエストが失敗した。
6.2 は `child` を持つ専用のロガーを求める。想定外の例外を残すだけなら、`maskedErrors.maskError` で足りる。

## 例外の中身を隠すとき

リゾルバーが投げた例外は `GraphQLError` に包まれ、元の例外は `originalError` に入る。次の点に注意する。

- 変数の誤り（必須の変数がないなど）も、`originalError` を持つ `GraphQLError` で届く。`originalError` があるものをすべて隠すと、
  直せるはずの誤りまで「サーバーのエラー」になる
- 実行を始めた後のエラーは `path` を持つ。`Int` の項目に文字列を返したときなど、ライブラリが作る文言にも値が入るため、
  `path` があり、自分で投げたものでないエラーは隠すほうに入れた

## 字句数の上限は、onParse の params では変わらない

`onParse({ params })` で `params.options` を書き換えても、`maxLexicalTokens` は効かなかった。`setParseFn` で構文解析の関数を
包むと効いた。

```ts
const limitTokens = {
  onParse({ parseFn, setParseFn }) {
    setParseFn((source, options) =>
      parseFn(source, { ...options, maxLexicalTokens: 3000 }),
    );
  },
};
```
