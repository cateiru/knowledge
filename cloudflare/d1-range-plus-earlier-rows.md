# D1（SQLite）で、最近の期間の全件と、それより前の N 件を、親ごとに 1 つの文で読む

「この 30 日の記録はすべて要る。ただし、数か月に 1 回しか記録しないものもあるので、直近の数回分も要る」というときの書き方。
2026年12月に、D1 と Drizzle（`drizzle-orm` 0.45）を使うアプリで実際に使った。

## 前提のテーブル

- `parents`：記録の対象
- `records`：記録。`(parent_id, performed_at)` にインデックスがある。`performed_at` は秒の整数

## 期間だけ・件数だけでは足りない

- 期間（`performed_at >= :from`）だけで絞ると、間隔の長いものは前回の記録すら入らないことがある
- 件数（新しいほうから N 件）だけで絞ると、1 日に何度も記録するもので、期間の途中までしか読めないことがある。
  件数を数えて表示していると、エラーにならずに少ない数が出る

## 読み始める日時を、サブクエリで求める

期間より前の N 件目の日時を求め、そこから後をすべて読む。条件が `performed_at` の下限 1 つにまとまる。

```sql
SELECT p.id, r.performed_at
FROM parents p
LEFT JOIN records r
  ON r.parent_id = p.id
  AND r.performed_at >= COALESCE((
    SELECT e.performed_at
    FROM records e
    WHERE e.parent_id = p.id AND e.performed_at < :from
    ORDER BY e.performed_at DESC
    LIMIT 1 OFFSET :n - 1
  ), 0)
ORDER BY p.id, r.performed_at;
```

- 期間より前の記録が N 件に満たなければ、サブクエリは `NULL` になる。`COALESCE` で 0 にすると、はじめから読む
- 読む行は、親ごとに「期間の件数 + N」ほどで止まり、記録が何年分たまっても増えない
- 同じ日時の記録がいくつもあると、N 件より少し多く読むことがある

`EXPLAIN QUERY PLAN`（sql.js の SQLite）では、記録もサブクエリも、次のようにインデックスの範囲で絞られていた。
本番の D1 の読み取り行数は測っていない。

```text
SEARCH records USING INDEX records_parent_id_performed_at_idx (parent_id=? AND performed_at>? AND performed_at<?) LEFT-JOIN
CORRELATED SCALAR SUBQUERY
SEARCH records USING INDEX records_parent_id_performed_at_idx (parent_id=? AND performed_at<?)
```

`performed_at >= :from OR id IN (新しいほうから N 件)` と `OR` でつなぐ書き方もあるが、インデックスで絞られるかが計画しだいになるので
選ばなかった（比べて測ってはいない）。

## 注意

- 論理削除の列があれば、外側とサブクエリの両方に条件を書く。片方だけだと、削除した記録も N 件に数えてしまう
- 必要なのが「記録のある日 M 日分」なら、同じ日に何度か記録することを見込んで、N を多めにする
- Drizzle の `db.select()` のサブクエリは、`sql` の中に `(${subquery})` と埋め込める。並べる順・`limit`・`offset` もそのまま使える
