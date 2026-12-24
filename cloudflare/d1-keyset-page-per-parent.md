# D1 で、複数の親の子を 1 ページずつ、カーソルで 1 つの文で読む

2026年12月に、D1（ローカルの Miniflare と sql.js）と Drizzle ORM で確かめた。GraphQL の `parents { children(first: 50, after: ...) }` の
ように、親ごとに子の 1 ページを読むとき、親の数だけ D1 と往復しないようにしたかった。

## 使った SQL

```sql
SELECT parent_ids.value AS parent_id, c.*
FROM json_each(?1) AS parent_ids
LEFT JOIN children c ON c.id IN (
  SELECT k.id FROM children k
  WHERE k.parent_id = parent_ids.value
    AND k.occurred_at <= ?2
    AND (k.occurred_at < ?2 OR k.id < ?3)
  ORDER BY k.occurred_at DESC, k.id DESC
  LIMIT ?4
)
ORDER BY c.occurred_at DESC, c.id DESC;
```

- 親の ID は JSON の配列にして 1 個の値で渡す。`IN (?, ?, ...)` と違い、D1 のバインドの上限（100 個）に当たらない
- `LIMIT` は「1 ページの件数 + 1」にし、余りの 1 件で次のページがあるかを決める
- `LEFT JOIN` にすると、子がない親も 1 行返る
- `EXPLAIN QUERY PLAN` で、`(parent_id, occurred_at)` のインデックスを `parent_id=? AND occurred_at<?` で使っていることを確かめた

## やめた方法

- `ROW_NUMBER() OVER (PARTITION BY parent_id ...)` で番号を付けて絞る方法。1 つの文にはなるが、絞る前に親のすべての子に番号を付けるので、
  読む行数が減らない
- 並び順の最後に `rowid` を使う方法。カーソルに入れると、全体の件数を推測できる値を外に出すことになる。日時と ID にすると、カーソルの行が
  物理削除されていても続きを読める

## 条件の書き方

`occurred_at < ? OR (occurred_at = ? AND id < ?)` ではなく、先に `occurred_at <= ?` を書いた。日時だけの範囲の条件が外側にあるので、
インデックスで絞れる。
