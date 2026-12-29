# Drizzle の D1 の batch で、同じ列名を JOIN した SELECT の値が入れ替わる

2026年11月に、Drizzle ORM（0.45 系）の `drizzle-orm/d1` で確かめた。

## 何が起きるか

Drizzle の D1 ドライバーは、ふつうの SELECT では D1 の `raw()`（列の値の配列）で結果を受け取り、位置で項目に当てはめる。

一方 `db.batch([...])` では、D1 の `batch()` が返す行（列名をキーにしたオブジェクト）を `Object.values` で配列に直してから当てはめる（`drizzle-orm/d1/session.js` の `batch` と `mapResult(result, true)`）。

そのため、別々のテーブルの同じ名前の列（`users.name` と `households.name` など）を選ぶ JOIN を `batch` に入れると、オブジェクトのキーが重なって片方が消え、値が 1 つずつずれて別の項目に入る。生成される SQL は `select "households"."name", "users"."name" ...` のように別名を付けないので、D1 側でも区別できない。

## 対処

- 読み取りは `batch` に入れず、`Promise.all` で並べる。ふつうの実行は `raw()` を使うので、列名が重なってもずれない。
- どうしても `batch` で読むなら、`sql<string>\`${households.name}\`.as("household_name")` のように別名を付けて、列名が重ならないようにする（こちらは試していない）。
- 書き込みの `RETURNING` は 1 つのテーブルの列だけなので、`batch` に入れても問題にならない。

## sql.js でテストするときの注意

D1 の代わりに sql.js を D1 と同じ形に包んでテストするなら、Drizzle が呼ぶ `prepare().bind().raw()`・`all()`・`run()`・`first()` と `batch()` を用意する。`raw()` は `statement.get()`（配列）、`all()` は `statement.getAsObject()`（オブジェクト）で返す。`batch()` は D1 と同じく `BEGIN`〜`COMMIT` で包み、失敗したら `ROLLBACK` すると、本番に近い振る舞いになる。

## 列名の重なりを、テスト用の DB で失敗させる

Drizzle の `drizzle-orm/sql-js` のドライバーに `batch` を足してテストする形（文を順に `await` するだけ）では、値はずれない。テストは通るのに、本番だけ値が入れ替わる。2026年12月に、Miniflare の D1 で同じ SELECT を実行して比べた結果は次のとおり。

```text
単独の実行: [{"parent":{"id":"a"},"child":{"id":"s1","parentId":"a"}}]
batch     : [{"parent":{"id":"s1"},"child":{"id":"a"}}]
```

どちらもエラーは出ない。`batch` の代わりの関数の中で、文ごとに列の名前を調べて失敗させると、どの文もふだんのテストで気づける。

```ts
function assertUniqueColumnNames(sqlite: Database, statement: object): void {
  // 途中で失敗させるテストが、クエリの代わりに Promise を並べることがある
  if (!("toSQL" in statement)) {
    return;
  }
  const { sql } = (statement as { toSQL: () => { sql: string } }).toSQL();
  const prepared = sqlite.prepare(sql);
  const names = prepared.getColumnNames();
  prepared.free();
  if (new Set(names).size < names.length) {
    throw new Error(`batch で読む列の名前が重なっています: ${sql}`);
  }
}
```

- sql.js の `prepare` は実行しないので、書き込みの文を渡してもデータは変わらない。
- はじめは `toSQL` があるかを確かめておらず、`Promise.reject(...)` を混ぜて途中の失敗を確かめるテストが、別のエラーで落ちた。

本物の D1 での確かめ方は [Vitest の中から Miniflare の D1 を使い、テスト用の DB との違いを確かめる](miniflare-d1-in-vitest.md) に書いた。

関連: [D1 の batch でまとめて削除する処理を sql.js でテストする](d1-batch-delete-sqljs-test.md)
