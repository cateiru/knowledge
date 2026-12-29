# Graphcache で union を読むと、読んだデータがすべて null になる

urql の Graphcache に型の情報を渡さずに union を読むと、応答は正しいのに `data` が `null` になることがある。2026年12月に、`@urql/exchange-graphcache` 9.0.3 で確かめた。

## 症状

- サーバーの応答は正しく、エラーも返っていない
- `useQuery` の結果は `data: null`、`error` なし。`data.item` のように読むと、画面がエラーになる
- 特定の種類のデータが混ざったときだけ起きる。ほかの種類では正しく動くため、気づきにくい

## 原因

Graphcache は、スキーマを渡さないと、`... on 型` が当てはまるかを推測で決める。型の名前が違っても、**フラグメントに書いた項目がすべてキャッシュにあれば、当てはまるとみなす**。`... on インターフェース` の場合もあるため、名前だけでは決められないからである。

次の 2 つの型は、どちらも `items` を持つため、取り違えられる。

```graphql
fragment ChartFields on Chart {
  __typename
  ... on ListChart {
    items { label valueText }
  }
  ... on RankingChart {
    items { label value valueText }
  }
}
```

`ListChart` を読むと、`items` があるので `... on RankingChart` も当てはまる。中の `value` はキャッシュにないため「まだ読んでいない項目がある」とされ、クエリ全体が `null` になる。

推測は、フラグメントのすぐ下の項目の名前だけで行われる。入れ子の中の違いは見ない。

## 直し方

`possibleTypes` で、union・interface に入る型を渡す。推測をやめ、確定的に判定するようになる。

```ts
cacheExchange({
  possibleTypes: {
    Chart: ["ListChart", "RankingChart"],
  },
});
```

`schema` にイントロスペクションの結果を渡しても直る。ただし、足りない項目を null にして先に返す動き（Schema Awareness）も有効になり、ブラウザに送る量も増える。判定だけを直したいなら `possibleTypes` で足りる。

## 書き忘れをテストで見つける

`possibleTypes` も、書き忘れても型エラーにならない。次の 2 つをテストにした。

- スキーマの抽象型（`isAbstractType`）と `schema.getPossibleTypes()` から作った一覧が、`possibleTypes` と一致する
- union のすべての型の見本をスキーマから作り、画面で使うクエリを**キャッシュを通して**読む。サーバー側のリゾルバーのテストだけでは、この不具合は見つからない

2 つめのテストは、`possibleTypes` を外すと `data` が `null` になって落ちることも確かめた。応答と比べるときは、クエリに書いていない `__typename` をキャッシュが取り除いて返すことに注意する。

関連: [Graphcache で、書き込みの後に古い一覧が残らないようにする](graphcache-updates-completeness.md)
