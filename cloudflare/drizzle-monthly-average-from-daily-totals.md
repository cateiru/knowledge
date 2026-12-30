# D1 の明細から、日ごとに足して月ごとに平均する（Drizzle の 2 段の集計）

2026年12月に、Drizzle ORM（0.45 系）と SQLite（sql.js・`node:sqlite`）で確かめた。

「1 日に何件かある記録を、日ごとに合計し、月ごとに 1 日あたりの平均を出す」を、明細を Worker に読み込まずに 1 つの文で求める。猫やユーザーなどの持ち主ごとに、1 年分でも最大 12 行だけが返る。

## 文の形

```ts
const days = db
  .select({
    ownerId: records.ownerId,
    month: sql<string>`strftime('%Y-%m', ${records.occurredAt}, 'unixepoch')`.as("month"),
    amount: sql<number>`sum(${items.amount})`.as("amount"),
    latestAt: sql<number>`max(${records.occurredAt})`.as("latest_at"),
  })
  .from(records)
  .innerJoin(items, eq(items.recordId, records.id))
  .where(/* 持ち主・期間・論理削除 */)
  .groupBy(records.ownerId, sql`${records.occurredAt} / ${sql.raw("86400")}`)
  .having(eq(count(), count(items.amount)))
  .as("days");

db.select({
  ownerId: days.ownerId,
  month: days.month,
  average: sql<number>`avg(${days.amount})`.as("average"),
  dayCount: count().as("day_count"),
})
  .from(days)
  .groupBy(days.ownerId, sql`${days.month}`);
```

## 注意すること

- **1 段で `avg` すると、明細 1 件あたりの平均になる。** 1 日あたりにしたいなら、先に日ごとの合計を作る。
- **値のわからない明細（NULL）がある日を、日ごと除く。** `sum` は NULL を飛ばすので、そのままだと合計が小さい日として平均に入る。`HAVING count(*) = count(列)` にすると、NULL が 1 つでもある日が消える。NULL になる列がいくつもあれば、列ごとに書く。
- **記録のない日は、0 としてではなく、ないものとして扱われる。** 何日分の平均かがわかるよう、日数（`count(*)`）も返し、日数が少ない月を使うかどうかは読んだ側で決める。
- **`sql` で作った列（`.as("month")`）は、サブクエリの外の `groupBy` にそのまま渡せない。** `Aliased<string>` は `SQL | SQLiteColumn` ではないという型エラーになる。`` sql`${days.month}` `` で包む。
- **日付で分ける式は、日時の持ち方で変わる。** 上の `/ 86400` と `strftime` は、時計の数字をそのまま UTC として保存している列の場合。本当の UTC を保存しているなら、時差の秒を足してから分ける。
- **12 か月の始まりは、きょうではなく、最後に数える日の月から戻る。** きのうまでを数えるのにきょうの月から戻ると、月のはじめの日に、1 日分も記録のない今月が入り、11 か月分しか比べられない。
- 列に付ける別名は、`db.batch` で読むなら重ならないようにする（[同じ列名で値が入れ替わる](drizzle-d1-batch-duplicate-columns.md)）。

## 速さと読み取り行数

返る行は 12 行でも、D1 の中では期間内の記録と明細をすべてたどる。課金の対象になる読み取り行数は、記録の数に応じて増える。

`(owner_id, occurred_at)` のインデックスがあれば、期間の外はたどらない。手元の SQLite に 3 年分（1 日 4 件・明細 2 つずつを 3 人分）を入れ、1 人の 1 年分を集計すると約 2ms だった。D1 での時間は測っていない。`EXPLAIN QUERY PLAN` で、記録が `SEARCH ... USING INDEX (owner_id=? AND occurred_at>? AND occurred_at<?)` になっていることを確かめておく。

## いくつかのテーブルで使い回す

テーブルごとに違うのは、内側の `FROM`・`JOIN`・`WHERE` だけ。内側の列・`GROUP BY`・`HAVING` と、外側の文を関数にすると、テーブルを足すときに書くものが少なくなる。

```ts
import { count, eq, max, sql } from "drizzle-orm";
import type { SQLiteColumn, SubqueryWithSelection } from "drizzle-orm/sqlite-core";

function dayColumns(ownerId: SQLiteColumn, occurredAt: SQLiteColumn, amount: SQLiteColumn) {
  return {
    ownerId: sql<string>`${ownerId}`.as("owner_id"),
    month: sql<string>`strftime('%Y-%m', ${occurredAt}, 'unixepoch')`.as("month"),
    amount: sql<number>`sum(${amount})`.as("amount"),
    latestAt: sql<number>`max(${occurredAt})`.as("latest_at"),
  };
}

const isKnownDay = (amount: SQLiteColumn) => eq(count(), count(amount));

function monthlyAverages(
  db: Db,
  days: SubqueryWithSelection<ReturnType<typeof dayColumns>, "days">,
) {
  return db
    .select({
      ownerId: days.ownerId,
      month: days.month,
      average: sql<number>`avg(${days.amount})`.as("average"),
      latestAt: sql`${max(days.latestAt)}`
        .mapWith((seconds: number) => new Date(seconds * 1000))
        .as("latest_record_at"),
    })
    .from(days)
    .groupBy(sql`${days.ownerId}`, sql`${days.month}`);
}
```

- **サブクエリを引数で受け取る型は、`SubqueryWithSelection<列の型, 別名>`。** 列を作る関数の `ReturnType` を渡せば、列を足したときに書き直さなくてよい。別名（`.as("days")` の文字列）も型に入るため、呼ぶ側で同じ名前にする。
- **`.mapWith(列)` は、列の型が具体的なときしか使えない。** 引数を `SQLiteColumn` で受け取り、それを `mapWith` に渡すと、値の型が `unknown` になる。`(seconds: number) => new Date(seconds * 1000)` のように、変換する関数を渡せば型が決まる。`mode: "timestamp"` の列は秒なので、1000 を掛ける。
- 内側の列を `sql` で作ると、どのテーブルの列を渡しても同じ型になる。外側の文が 1 つで済むのはこのため。
