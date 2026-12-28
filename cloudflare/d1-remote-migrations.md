# D1 のマイグレーションを本番に手動で適用する

Workers Builds でデプロイしていても、D1 のマイグレーションは自動では適用されない。`wrangler d1 migrations apply --remote` を手で実行したときだけ適用される。2026年11月に wrangler 4.158 で試した手順をまとめる。

## 手順

まず、未適用のマイグレーションを確かめる。

```sh
wrangler d1 migrations list <binding> --remote
```

`Migrations to be applied:` に出たものが、次の `apply` で適用される。

```sh
wrangler d1 migrations apply <binding> --remote
```

対話できない環境（AI エージェントのシェルなど）では、確認のプロンプトに `Using fallback value in non-interactive context: yes` と出て、そのまま適用される。確認なしで進むので、`list` で中身を見てから実行する。

## 列が追加されたかを確かめる

適用後にもう一度 `list` を実行すると `No migrations to apply!` になる。実際に列ができたかは、`sqlite_master` と `pragma_table_info()` を結合した SELECT で確かめられた。

```sh
wrangler d1 execute <binding> --remote --json --command \
  "SELECT m.name AS tbl, p.name AS col FROM sqlite_master m, pragma_table_info(m.name) p WHERE m.name IN ('<table1>','<table2>') AND p.name='<column>'"
```

`--json` を付けると、`results` に一致した表と列が並ぶ。付けないと統計の情報ばかりが表示されて、結果が見づらい。

`pragma_table_info()` は、使い方によっては D1 に拒否されたことがある。上の形の SELECT では通ったが、ほかの書き方で通るかは確かめていない。

拒否されたときは `SQLITE_AUTH` のエラーになった。その場合は、`sqlite_master` の `sql` 列（`CREATE TABLE` の文）を読めば、列が追加されたかを確かめられる。

```sh
wrangler d1 execute <binding> --remote --json --command \
  "SELECT sql FROM sqlite_master WHERE type='table' AND name='<table>'"
```

## 7403 のエラーは一度再試行する

`migrations list --remote` が、一度だけ次のエラーで失敗した。

```text
The given account is not valid or is not authorized to access this service [code: 7403]
```

`wrangler whoami` ではトークンに `d1 (write)` のスコープがあり、同じコマンドをそのまま再実行したら通った。一時的なエラーだったと考えられる（原因は確かめていない）。`wrangler login` でトークンを作り直す前に、まず再試行する。

## プレビュー用の D1 も忘れない

Worker Previews でプレビュー専用の D1 を使っている場合、そちらにも同じマイグレーションを適用する必要がある。本番だけ適用すると、プレビューで新しい列を読むページが失敗する。プレビュー用の設定ファイルを分けているなら、`--config` で指定して適用する。

```sh
wrangler d1 migrations apply <binding> --remote --config <preview-config>.toml
```

プレビュー専用の D1 の作り方は [Cloudflare Worker Previews をプレビュー専用のリソースで使う](worker-previews.md) を参照。

## マージ前のブランチのマイグレーションを適用する

マージと同時にデプロイされる構成で、新しいコードが新しい列を必ず読み書きするときは、マージより先に適用しておく必要がある（あとから適用すると、その間の書き込みが失敗する）。2026年11月に wrangler 4.165 で、次の手順で適用できた。

先に、適用しても今のコードに影響しないかを SQL で確かめる。テーブルやインデックスの作成と、NULL を許す列の追加だけなら、古いコードはそのまま動く。列の削除や名前の変更、`NOT NULL` で既定値のない列の追加が混ざっている場合は、先に適用できない。

手元の作業中のブランチを切り替えなくて済むように、PR のブランチを worktree に取り出す。`main` の最新を取り込んでいるかも確かめる。

```sh
git fetch origin
git worktree add --detach /path/to/worktree origin/<branch>
cd /path/to/worktree
git merge-base --is-ancestor origin/main HEAD && echo ok
```

worktree で依存をインストールし直さなくても、元のリポジトリの wrangler を worktree の中で実行すれば、worktree の設定ファイルと `migrations_dir` が使われる。

```sh
/path/to/repo/node_modules/.bin/wrangler d1 migrations list <binding> --remote
```

ここに PR のマイグレーションだけが出ることを確かめる。ほかのものが出たら、それも一緒に適用されてしまう。

プレビュー用の D1 があれば、先にそちらで試す。本番に適用する直前には、Time Travel のブックマークを控えておくと、問題があったときにその時点へ戻せる（控えただけで、実際の復元は試していない）。

```sh
wrangler d1 time-travel info <binding>
wrangler d1 migrations apply <binding> --remote
```

復元はデータベース全体を戻すため、ブックマークのあとに書き込まれたデータも消える。追加だけのマイグレーションなら、戻さずに残しておいても害は少ない。

追加した列が読めるかは、`COUNT` で確かめるのが簡単だった。列がなければエラーになり、あれば既存の行が NULL のままであることも 0 という結果で分かる。

```sh
wrangler d1 execute <binding> --remote --json --command \
  "SELECT COUNT(<column>) AS filled, COUNT(*) AS total FROM <table>"
```

終わったら worktree を消す。

```sh
git worktree remove /path/to/worktree
```

## 列を消すマイグレーションは、デプロイの後に適用する

列の追加とは逆に、列の削除は、その列を読まないコードのデプロイが終わってから適用する。2026年12月に、次の順で適用した。

1. マージし、同じ DB を使うすべての Worker のデプロイが終わるのを待つ。`wrangler deployments list --json` の最後の要素で、
   新しい版が 100% になっているかを見る。
2. 待つ間に別の PR が自動でマージされることもある。見覚えのないデプロイがあったら、`git fetch` して `main` の新しい
   コミットのものかを確かめる。
3. `migrations list` で、未適用が消すマイグレーションだけであることを確かめ、Time Travel のブックマークを控える。
4. プレビュー用の D1 に適用し、問題がなければ本番に適用する。
5. 列が消えたかを、`sqlite_master` で確かめる。インデックスの行も `tbl_name` で一緒に見られる。

```sh
wrangler d1 execute <binding> --remote --json --command \
  "SELECT COUNT(*) AS refs FROM sqlite_master WHERE tbl_name='<table>' AND sql LIKE '%<column>%'"
```

SQLite の仕様では、インデックスがある列は、先に `DROP INDEX` しないと `DROP COLUMN` できない。drizzle-kit 0.31 の `generate` は、
この順番で SQL を作った。

プレビュー用の D1 をすべてのブランチで共有していると、変更を取り込んでいないブランチのプレビューは、適用した後に
エラーになる。`main` を取り込めば直る。

`--config <file>` を変数に入れて渡すと、zsh では 1 つの引数になって失敗する
（[zsh で、変数に入れたコマンドが「command not found」になる](../shell/zsh-variable-command-no-word-splitting.md)）。
指定が抜けたまま動くと本番に適用されるおそれがあるため、`--config` はコマンドに直接書く。
