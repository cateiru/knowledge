# D1 を使う Go の DB ライブラリを選ぶ（ent・sqlc・bun）

Drizzle でマイグレーションを管理している D1 を、Go からも読み書きするために比べた。結論は sqlc。2026年12月に、ent v0.14.6・sqlc v1.31.1・bun v1.3.0 で確かめた。

## D1 の制約が選び方を決める

D1 は `BEGIN`〜`COMMIT` の対話的なトランザクションを使えない。複数の書き込みをまとめるには、文を並べて `batch` に渡す。そのため、次の 2 つができるかで選ぶ。

- 単純な操作で、勝手に `BEGIN` を呼ばないか
- 実行せずに、SQL とパラメーターだけを取り出して並べられるか

| ライブラリ | `BEGIN` を呼ぶか | `batch` に並べられるか |
| --- | --- | --- |
| ent | `UpdateOne` と、関連（edge）の付け外しを伴う更新で呼ぶ | 向いていない |
| sqlc | 呼ばない | `DBTX` を実装した「溜めるだけの型」を渡せばできる |
| bun | （試していない） | `String()` で、値を埋め込んだ SQL の文字列にできる |

ent が何を呼ぶかは、`dialect.Driver` を包んで `Exec`・`Query`・`Tx` を表示すると分かる。1 件の作成・条件での更新・一括作成・読み込み・削除は `BEGIN` なしだったが、よく使う `UpdateOne` が呼ぶため、D1 では使いにくい。

sqlc は、生成されたコードが `DBTX`（`ExecContext` など）を受け取る。`ExecContext` で SQL と引数を溜めるだけの型を渡すと、生成された `:exec` の関数をそのまま `batch` に並べられる。更新した行数は、`batch` を送ったあとの結果から読む。

`INSERT ... SELECT ... WHERE EXISTS (...)` のような条件つきの書き込みも、sqlc はそのまま生成できる。

## sqlc は Drizzle のマイグレーションを直接読めない

`schema` に Drizzle の出力先を指定すると、テーブルが見つからないというエラーになる。

```text
relation "users" does not exist
```

原因は、sqlc の SQLite のパーサーが、バッククォートで囲んだ `CREATE TABLE` の名前を正しく扱えないこと。二重引用符なら通る。バッククォートを置き換えるだけでは足りず、`ALTER TABLE ... DROP COLUMN` のあるマイグレーションで `column ... does not exist` になった。

すべてのマイグレーションを SQLite に適用してから、できあがったスキーマを書き出すと読める。この方法で 53 テーブルすべての型を生成できた。

```python
import glob
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("PRAGMA foreign_keys=OFF")
for path in sorted(glob.glob("drizzle/*.sql")):
    db.executescript(open(path).read().replace("--> statement-breakpoint", ""))
rows = db.execute(
    "SELECT sql FROM sqlite_master WHERE sql IS NOT NULL ORDER BY type DESC, name"
)
print(";\n".join(row[0] for row in rows).replace("`", '"') + ";")
```

テーブル定義の元は Drizzle の 1 か所のままなので、二重に管理しなくて済む。ent はスキーマを Go でも書くため、ずれを確かめる仕組みが別に要る。

## sqlc のクエリを書くときの注意

- `sqlc.arg()` と `?` を同じクエリに混ぜない。生成された SQL に `?2` と番号なしの `?` が混ざり、番号なしの `?` は SQLite では直前の番号の次になるため、引数の並びと合わなくなる
- サブクエリで別のテーブルを参照する `UPDATE` では、列に表名を付ける（`WHERE users.id = ...`）。付けないと `column reference "id" is ambiguous` になる
- 可変長の一覧は `WHERE id IN (SELECT value FROM json_each(sqlc.arg(ids)))` にして、JSON の文字列で渡す。D1 の [1 文 100 個までのバインド](d1-bound-parameter-limit.md)を超えない
