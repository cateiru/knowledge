# D1 で、求めた結果を「元のデータが変わるまで」残す（トリガーで番号を増やす）

多くのテーブルから読んで計算した結果を、親（ユーザーやグループなど）ごとに 1 行残しておき、元のデータが変わるまで使い回す仕組みを、Cloudflare D1 と Drizzle で作ったとき（2026年12月）に確かめたこと。

## 形

- `<parent>_revisions`：元のデータが変わるたびに増える番号。親ごとに 1 行で、行がなければ 0 とみなす
- `<parent>_caches`：結果の JSON、読んだときの番号、アプリの版、期限

読むときは 2 つを JOIN し、番号・版・期限がすべて合う行だけを使う。1 回の往復で済む。

日時（最終更新日時）ではなく番号にしたのは、`unixepoch()` が秒単位で、同じ秒に 2 回変わると見分けられないため。

## 番号はトリガーで増やす

書き込む場所が多く、別の Worker からも書き込まれる場合、アプリの中で番号を増やすと、足し忘れに気づけない。トリガーなら、元の書き込みと同じトランザクションで必ず増える。

```sql
CREATE TRIGGER `revisions_on_items_update` AFTER UPDATE ON `items`
BEGIN
  INSERT INTO `parent_revisions` (`parent_id`, `revision`)
  SELECT `id`, 1 FROM `parents` WHERE `id` = NEW.`parent_id`
  ON CONFLICT (`parent_id`) DO UPDATE SET `revision` = `revision` + 1;
END;
```

- 値を直接 `VALUES` に書かず、`parents` から `SELECT` する。親を削除する途中で子の行を消したときにもトリガーは動くため、親がもういない場合に外部キー違反で削除ごと失敗するのを防ぐ
- 番号とキャッシュの外部キーは `ON DELETE CASCADE` にする。親を消す前に番号の行を消しても、その後の子の削除でトリガーがまた行を作るため
- すべてのテーブルに付けなくてよい場合もある。どの書き込みでも必ず 1 行足す変更履歴のテーブルがあれば、そこに 1 つ付けるだけで済み、子の行をまとめて物理削除するときに何度も動くこともない

## ハマりどころ

- drizzle-kit はトリガーを管理しない。生成されたマイグレーションに手で書き足す。Drizzle の sql.js 用のマイグレーターでも、`--> statement-breakpoint` で区切れば、そのまま適用できた
- `wrangler d1 migrations apply --local` でも適用できた。リモートでは、改行が CRLF だと `incomplete input` で失敗する不具合の報告がある（[workers-sdk の issue 14991](https://github.com/cloudflare/workers-sdk/issues/14991)）。LF で保存する
- 本文に `CASE … END` を書くと、文に分ける処理が `BEGIN … END` の終わりと取り違えるおそれがあると考え、`coalesce((SELECT …), (SELECT …))` で書いた（取り違えが実際に起きるかは試していない）
- テーブルを作り直すマイグレーション（新しいテーブルを作る → `DROP TABLE` → `RENAME`）に影響する。SQLite（sql.js）で次の 2 つを確かめた
  - トリガーの付いたテーブルを `DROP TABLE` すると、トリガーもエラーなしで消える
  - 別のトリガーの本文に出てくるテーブルを `DROP TABLE` すると、続く `ALTER TABLE … RENAME TO` が `error in trigger <名前>: no such table: main.<テーブル>` で失敗する

作り直すときは、先に `DROP TRIGGER` し、最後にトリガーを作り直す。消えたことにはエラーで気づけないため、「計算が読むテーブルは、変わると番号が増える」ことをテストで確かめる。計算が発行した SQL から `FROM`・`JOIN` のテーブル名を取り出し、確かめた一覧と比べると、新しいテーブルを読み始めたときにもテストが落ちる。

## 古い結果を残さないための注意

- 親の行と番号は、元のデータと同じ `batch` で読む。先に読んでおいた親の行を使うと、あいだに編集されたとき、編集前の結果を新しい番号で残してしまう
- 残すのは応答を返した後（`waitUntil`）でよい。`INSERT … SELECT … WHERE` で、今の番号が読んだときと同じ場合だけ書き込む
- コードを変えてデプロイした後に、古いコードの結果を使わないよう、Worker の版の ID を一緒に残す。`version_metadata` のバインディングで取れる

  ```toml
  [version_metadata]
  binding = "CF_VERSION_METADATA"
  ```

  `getPlatformProxy` を使う開発サーバーでは、コードを書き換えても ID が変わらないため、ID を渡さずに毎回計算する
- 今の時刻で変わる値があると、日付が変わるまでという期限では長すぎる。計算に今の時刻を渡す代わりに「この時刻を過ぎたか」を答える関数を渡し、まだ来ていない時刻のうちいちばん早いものを覚えておくと、期限を計算の中身から決められる
