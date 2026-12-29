# サーバーが「きょう」から計算する表示を、応答を差し替えて VRT で撮る

「前回から N 日たちました」のような文を、サーバーが今日の日付と記録から作って返す画面を VRT で撮る方法。2026年12月に、Playwright と GraphQL の SPA で確かめた。

## 困ること

ブラウザの時計を固定しても、サーバーの日時は変わらない。文だけでなく、表示される件数まで日によって変わるため、文字の置き換えやマスクでは固定できない。

## 選んだ方法

`page.route` で応答を受け取り、日付で変わる項目だけを固定の値に差し替える。ほかの項目は本物の応答のまま残す。

```ts
await page.route("**/graphql", async (route) => {
  const { query, variables } = route.request().postDataJSON();
  if (!/\bhighlights\b/.test(query)) {
    return route.fallback();
  }
  const response = await route.fetch();
  const body = await response.json();
  if (body.data?.item) {
    body.data.item.highlights = FIXED.slice(0, variables.first);
  }
  await route.fulfill({ response, json: body });
});
```

テストデータの日付を工夫する方法は採らなかった。計算で出る種類が増えるたびに、写るものが変わってしまうため。

## 注意すること

- `page` の fixture に入れて、すべてのテストに効かせる。個別に呼ぶ形だと、後から足したテストで呼び忘れ、翌日に差分が出る
- 差し替えている途中でテストが終わると、失敗になるおそれがある（実際には起きる前に備えた）。fixture の最後で `page.unrouteAll({ behavior: "ignoreErrors" })` を呼ぶ
- テストの中で後から `page.route` を足すと、そちらが先に使われる。読み込みの失敗を撮るときは、同じ URL に `route.abort()` を足せばよい
- 正規化したキャッシュ（Graphcache など）を使う画面では、固定の値にも、入れ子の中まで `__typename` を入れる
- 本物の応答を通らなくなるため、実際の記録から表示されることは E2E で別に確かめる
- 固定の値には、本番のデータでまだ出ていない種類も入れておくとよい。この方法で撮り始めたときに、特定の種類だけ画面がエラーになる不具合が見つかった（[Graphcache で union を読むと、読んだデータがすべて null になる](../graphql/graphcache-possible-types.md)）

関連: [VRT でブラウザの `new Date()` を固定し、日付のためのマスクをなくす](freeze-browser-clock.md)
