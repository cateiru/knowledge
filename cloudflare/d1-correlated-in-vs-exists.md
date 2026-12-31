# D1（SQLite）で、相関サブクエリの IN が件数の 2 乗の行を読む

D1 の読んだ行の数（`meta.rows_read`）を文ごとに調べて、いちばん多かった文を直したとき（2026年12月）のメモ。

## 起きたこと

親の ID の一覧を `json_each` で渡し、多対多の紐付けで絞って読む文で、次のように書いていた。

```sql
SELECT … FROM json_each(?) AS parent_ids
INNER JOIN items ON items.group_id = (…)
  AND items.id IN (SELECT item_id FROM item_parents WHERE parent_id = parent_ids.value)
```

`IN` の中が外側の `parent_ids.value` に左右されるため、SQLite は結果を使い回さず、`items` の 1 行ごとに、その親の紐付けをすべて読み直す。読む行は「`items` の件数 × 紐付けの件数」になる。150 件ほどの読み取りで約 15,000 行を読んでいた。

## 直し方

紐付けの主キーが `(item_id, parent_id)` なら、`EXISTS` で 1 行だけ引く。

```sql
  AND EXISTS (
    SELECT 1 FROM item_parents
    WHERE item_id = items.id AND parent_id = parent_ids.value
  )
```

同じデータで、読む行は約 300 行になった。`EXPLAIN QUERY PLAN` では、`SEARCH item_parents USING COVERING INDEX sqlite_autoindex_item_parents_1 (item_id=? AND parent_id=?)` になる。

`IN` の中が外側の行に左右されない（`parent_id = ?` のように値を渡す）ときは、この問題は起きないと考えられる（このときは試していない）。

## ANALYZE で遅くなることもある

同じ計測で、手元の D1 に `ANALYZE` を実行してから測ると、読む行が 3 倍から 5 倍に増えた。親ごとのインデックスではなく、日時の範囲で、すべての親の行を読む計画に変わった文があったため。D1 で `ANALYZE` や `PRAGMA optimize` を実行するときは、先に手元で計画と読む行の数を比べる。

## 測り方

- wrangler の `getPlatformProxy({ configPath, persist: false })` で手元の D1 を作り、マイグレーションとデータを入れて `batch` の結果の `meta.rows_read` を足す
- `env.DB` を `Proxy` で包み、`prepare` に渡された SQL と `meta` を並べると、どの文が多いかがわかる
- 応答までの時間は、`getPlatformProxy` のやり取りがほとんどを占めるため、本番の目安にはならなかった。読む行の数と往復の数で比べる
