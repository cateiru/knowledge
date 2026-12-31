# D1 で、6 個以上の SELECT を UNION ALL でつなげる

2026年12月に、ローカルの D1（`wrangler d1 execute --local`）と Drizzle ORM で確かめた。種類ごとに分かれた 12 個のテーブルから、
「記録のある日付」と「記録の数」を 1 つの文で読みたかった。

## 上限は 5 個

D1 では、`UNION`・`UNION ALL`・`INTERSECT`・`EXCEPT` でつなげる SELECT は 5 個まで
（[D1 の上限](https://developers.cloudflare.com/d1/platform/limits/)）。6 個以上をつなげると、次のエラーで失敗する。

```text
too many terms in compound SELECT
```

ふつうの SQLite の既定値は 500 個なので、sql.js や better-sqlite3 で動くテストでは気づけない。

## 入れ子にすれば、もっとつなげられる

上限は、かっこの中ごとに数えられる。5 個ずつまとめて、サブクエリにしてからつなげる。

```sql
SELECT * FROM (SELECT ... UNION ALL SELECT ... /* 5 個まで */)
UNION ALL
SELECT * FROM (SELECT ... UNION ALL SELECT ...)
```

Drizzle の `sql` なら、個数を気にせずに使える関数にできる。

```ts
function unionAll(selects: readonly SQL[]): SQL {
  if (selects.length <= 5) {
    return sql.join([...selects], sql` UNION ALL `);
  }
  return unionAll(
    chunk(selects, 5).map((part) => sql`SELECT * FROM (${unionAll(part)})`),
  );
}
```

次の形でも動くことを確かめた。

- 入れ子の外側に `LIMIT` を付ける
- `json_each` で渡した親の ID ごとの、相関サブクエリの中に置く

実行計画では、入れ子の中の SELECT も、それぞれのテーブルのインデックスで読んでいた。

## テスト用の DB でも失敗させる

sql.js を使うテストでは、実行する SQL を受け取るところ（Drizzle なら `logger` の `logQuery`）で、かっこの深さごとに
`union`・`intersect`・`except` の数を数え、上限を超えたら例外にした。引用符で囲んだ名前・文字列の中は読み飛ばす。
バインドパラメーターの上限（100 個）も、同じところで確かめられる。

## 数は、必要なところまで数えてやめる

「100 件・500 件・1,000 件になった」を知るだけなら、すべてを数えなくてよい。サブクエリに `LIMIT` を付けると、そこで読むのをやめる。

```sql
SELECT count(*) FROM (<UNION ALL の文> LIMIT 1000)
```

「この 7 日間で達したか」は、7 日より前に作った行だけの数も同じように数え、`前の数 < 区切り <= 今の数` で決める。2 つの数は
**別々に** `LIMIT` を付けて数える。1 つの `LIMIT 1000` の中で `sum(created_at < ...)` のように数えると、どの行が 1,000 件に
入るかで前の数が変わってしまう。

## 日付だけなら、重複を除いて 1 行にまとめる

「何日続けて記録したか」には、日付だけがあればよい。1 日に何件もある記録を、行のまま 1 年分は返さない。

```sql
SELECT json_group_array(DISTINCT date(at, 'unixepoch')) FROM (<UNION ALL の文>)
```

`date(..., 'unixepoch')` は UTC の日付になる。日本時間の数字を UTC として保存しているならそのままでよいが、実際の UTC の日時を
保存しているなら、時差を足してから日付にする。
