# D1（SQLite）で「最近はじめて記録したもの」を、古い記録をたどらずに読む

「この 14 日間に、はじめて使った商品」のように、最近のうち初めて出てきたものを探すときの書き方。
2026年12月に、D1 と Drizzle を使うアプリで実際に使った。

## 前提のテーブル

- `records`：記録。`(owner_id, occurred_at)` にインデックスがある
- `items`：記録の明細。`record_id` と `product_id` に、それぞれインデックスがある

## 素直な書き方の問題

商品ごとに、すべての記録から最初の日時を求めると、記録が長くたまるほど読む行が増える。D1 は読んだ行の数で課金されるため、
ページを開くたびに実行する文では避けたい。

```sql
SELECT i.product_id, MIN(r.occurred_at) AS first
FROM records r JOIN items i ON i.record_id = r.id
WHERE r.owner_id = ?
GROUP BY i.product_id
HAVING first >= :from;
```

## 最近の商品だけを集めて、前の記録がないことを確かめる

最近の記録に出てくる商品だけを集め、商品ごとに 1 回だけ、`:from` より前の記録がないことを確かめる。

```sql
SELECT i.product_id, MIN(r.occurred_at) AS first
FROM records r JOIN items i ON i.record_id = r.id
WHERE r.owner_id = :owner AND r.occurred_at >= :from
GROUP BY i.product_id
HAVING NOT EXISTS (
  SELECT 1
  FROM items ei CROSS JOIN records er
  WHERE ei.product_id = i.product_id
    AND er.id = ei.record_id
    AND er.owner_id = :owner
    AND er.occurred_at < :from
);
```

- `NOT EXISTS` を `WHERE` ではなく `HAVING` に置くと、明細の行ごとではなく、商品ごとに 1 回で済む
- **`NOT EXISTS` の中は `JOIN` ではなく `CROSS JOIN` にする。** SQLite は `CROSS JOIN` の左右の順番を変えないため、商品の明細から先に
  読ませられる（結合の条件は `WHERE` に書けばよく、結果は `JOIN` と同じ）
  - 明細から読むと、前から使っている商品は、たいてい 1 件目で見つかって終わる。はじめての商品は、そもそも明細が少ない
  - `JOIN` のままだと、持ち主の古い記録から順にたどる計画が選ばれた。はじめての商品では見つからないため、古い記録を最後まで読む

## 確かめたこと

SQLite 3.55.0 に、3 年分・1 日 4 件の記録を入れて比べた。手間は、SQLite の命令の数（およその値）で比べた。

| 書き方 | 命令の数 | `NOT EXISTS` の中で先に読むもの |
| --- | --- | --- |
| すべての記録から `MIN` を求める | 約 176,000 | - |
| `NOT EXISTS` の中が `JOIN` | 約 72,000 | 持ち主の古い記録 |
| `NOT EXISTS` の中が `CROSS JOIN` | 約 2,900 | 商品の明細 |

本番の D1 の読み取り行数は測っていない。計画は、`EXPLAIN QUERY PLAN` を文の前に付けると見られる。

## 注意

- 同じ商品を多くの持ち主が使うときは、別の持ち主の明細も読むため、商品から読むほうが遅くなることがある。データの偏りに合わせて選ぶ
- Drizzle では `.crossJoin(table)` と `.having(notExists(subquery))` で書ける
- 使い始めたばかりの人は、どの商品も「はじめて」になる。持ち主の最初の記録の日時も一緒に読み、その日の商品を除くとよい
