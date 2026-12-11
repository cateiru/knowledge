# Workers Builds で pnpm モノレポのサブパッケージの Worker をデプロイする

pnpm ワークスペースのモノレポで、リポジトリのルートとは別に `packages/<name>` に置いた
2つ目の Worker を、Workers Builds（Git 連携）で自動デプロイし、Worker Previews でプレビューも
作れるようにしたときに分かったことをまとめる（2026年11月時点、wrangler 4.157.0）。

ドキュメントと wrangler の実装で確かめた内容と、まだ試していない内容を分けて書く。
Worker Previews そのものの注意点は [Cloudflare Worker Previews をプレビュー専用のリソースで使う](worker-previews.md) を参照。

## 1つのリポジトリに複数の Worker をつなぐ

ドキュメントの手順は、Worker ごとに同じリポジトリをつなぎ、Root directory をそれぞれのパスにするというもの。

- Root directory：`wrangler.jsonc` がある場所で、ビルドとデプロイのコマンドもここで実行される。
  サブパッケージの Worker なら `packages/<name>` にする。
- リポジトリのルートを Root directory にすると、ルートの wrangler の設定（別の Worker の `name`）が
  読まれてしまう。

## Build watch paths

変更されたファイルで、ビルドするかどうかを Worker ごとに絞れる（Settings → Build → Build watch paths）。

- 既定は Include が `*`（すべて）、Exclude が空。
- `*` は0文字以上に一致する。ドキュメントでは、ルールの先頭か末尾に置く例（`packages/<name>/*`）しか
  説明されていない。途中に置いたときの動きは書かれていない。
- push に含まれる各パスについて、先に Exclude を評価し、残ったパスを Include と照合する。
  1つでも一致すればビルドする。
- 変更ファイルが0件、3,000件以上、またはコミットが20件以上の push は、ルールにかかわらずビルドする。
- 本番のブランチとプレビューのブランチの両方に効くかは、ドキュメントからは読み取れなかった（未確認）。

サブパッケージの Worker では、Include を次のようにした。

```text
packages/<name>/*
pnpm-lock.yaml
pnpm-workspace.yaml
```

ルートの `package.json` は、PR ごとにバージョンを上げる運用だと毎回ビルドが走るので含めなかった。

サブパッケージがパッケージの外のファイル（ルートのアプリの DB スキーマや、純粋な関数のファイルなど）を
相対パス（`../../../src/...`）で import するときは、そのファイルも Include に足す。足さないと、その
ファイルだけを変えた push ではビルドが走らず、サブパッケージの Worker が古いまま残る（ルールからの推論で、
実際に古いまま残るのは確かめていない）。GitHub Actions で「サブパッケージに関わる変更か」を判定して
ジョブを絞っているなら、その判定のパターンにも同じファイルを足す。import を増やした PR で、
両方を一緒に直すのを忘れやすい。
ルートの Worker のほうは、Exclude に `packages/<name>/*` を入れると、サブパッケージだけを変えた
push でビルドが走らなくなる。

## 依存のインストール

Workers Builds は依存を自動でインストールする。ドキュメントで確かめられたのは次のことだけ。

- 使うパッケージマネージャーはリポジトリの lockfile で決まる。
- pnpm のバージョンは、Root directory の `package.json` の `packageManager` を読み、Root directory が
  リポジトリのルートでなければ、ルートの `package.json` の `packageManager` も読む（両方書くなら同じ値にする）。
- Build variables に `SKIP_DEPENDENCY_INSTALL` を `1` か `true` で設定すると、自動インストールをやめられる。

Root directory に lockfile がない（ワークスペースのルートにしかない）ときに、どこの lockfile を見て
何をインストールするのかはドキュメントに書かれていなかった。そこで、自動インストールをやめて、
ビルドコマンドで明示的にインストールする設定にした（実際のビルドではまだ試していない）。

```text
Build variables:  SKIP_DEPENDENCY_INSTALL = true
Build command:    pnpm install --frozen-lockfile
Deploy command:   npx wrangler deploy
Non-production branch deploy command:  npx wrangler preview --ignore-base-config
```

pnpm はサブディレクトリで実行してもワークスペースのルートを見つけ、ワークスペース全体をインストールする。
実際のビルドでは、ログに `SKIP_DEPENDENCY_INSTALL is present in environment. Skipping automatic dependency installation.`
が出たあと、ビルドコマンドの pnpm がワークスペースのルートの lockfile（`../../pnpm-lock.yaml`）で
インストールし、成功した（2026年11月に確認）。

なお、Root directory をリポジトリのルート（`/`）にしていたときの自動インストールは
`pnpm install --frozen-lockfile` を実行していた。Root directory がサブディレクトリのときの自動インストールの
動きは試していない。

## プレビューのビルド設定はブランチごとにコピーされる

ダッシュボードや API の「プレビューのビルド設定」（`previews_base_config`）は、ブランチで最初にビルドが
走ったときに、そのブランチ専用のトリガーにコピーされる。あとから `previews_base_config` を変えても、
すでにあるブランチのトリガーは古い設定のままで、次の push でも古い設定でビルドされる（実際に起きた）。

Cloudflare CLI（`cf`）では、`--patch-existing-previews true` を付けると既存のプレビューのトリガーにも当たる。

```sh
cf workers scripts search --name <Worker 名>        # id が Worker のタグ
cf builds workers get <Worker のタグ>                # 今の設定
cf builds workers update <Worker のタグ> --patch-existing-previews true --body '{"previews_base_config": {...}}'
cf builds triggers list --external-script-id <プレビューの ID>   # ブランチのトリガーに反映されたか
cf builds create <トリガーの UUID> --body '{"branch":"<ブランチ名>"}'  # ビルドをやり直す
cf builds logs get <ビルドの UUID>
```

ブランチのトリガーの `external_script_id` は、Worker のタグではなくプレビューの ID になっている。
ビルドの詳細（`cf builds get <ビルドの UUID>`）の `trigger` で確かめられる。

## 新しい Worker に cf で Workers Builds をつなぐ

ダッシュボードを使わず、Cloudflare CLI（`cf`）で、サブパッケージの Worker に本番のビルドだけをつないだ
（2026年12月、cf 0.15.0）。

`cf builds workers create` は Worker のタグ（`script_tag`）を求めるので、Worker がまだないときは、
先に一度 `wrangler deploy` を手で実行して Worker を作る。タグは `cf workers get <Worker 名>` の `id`。
リポジトリの情報（`repo_id`・`provider_account_id` など）は、同じリポジトリをつないだ既存の Worker の
`cf builds workers get <タグ>` から写せる。

**プレビューを使わない（`previews_enabled: false`）ときも、`previews_base_config` が必須。**
本文に入れずに `--body` で送ると、`[12002] Invalid request body` としか返らず、原因がわからない。
個々のオプションで指定すると `--previews-base-config-build-command is required` と出て、ここで気づけた。
`production_settings` と同じ中身を入れておけばよい。`root_directory` は、オプションにはないが本文では渡せた。

```sh
PS='{"build_command":"pnpm install --frozen-lockfile","deploy_command":"pnpm run deploy","root_directory":"/packages/<name>","build_token_uuid":"<トークンの UUID>","path_includes":["packages/<name>/*","pnpm-lock.yaml","pnpm-workspace.yaml"],"path_excludes":[]}'
cf builds workers create --body "{\"script_tag\":\"<タグ>\",\"git_repository\":{...},\"previews_enabled\":false,\"production_settings\":$PS,\"previews_base_config\":$PS}"
```

ビルドトークンの UUID は `cf builds tokens list` で探す。既存の Worker と同じものを使ってよい。

作成直後は、指定していないのに `build_caching_enabled` が `true` になっていた。ほかの Worker と
そろえるなら `cf builds workers update <タグ> --production-settings-build-caching-enabled false` で直す。

Build variables（`SKIP_DEPENDENCY_INSTALL` など）は、作成のあとにトリガーに対して入れた。作成の本文に
`environment_variables` を入れられるかは試していない（最初に入れたときは `previews_base_config` がなくて
12002 になり、通ったときの本文には入れなかった）。

```sh
cf builds triggers list --external-script-id <タグ>      # トリガーの UUID
cf builds triggers environment-variables upsert <トリガーの UUID> \
  --body '{"SKIP_DEPENDENCY_INSTALL":{"value":"true","is_secret":false}}'
```

つないだあとは、`cf builds create <トリガーの UUID> --body '{"branch":"main"}'` で一度ビルドし、
`cf builds get <ビルドの UUID>` の `build_outcome` が `success` になることを確かめた。手でデプロイしたあとに
シークレットを設定していても、このビルドで出た版にシークレットは引き継がれていた。

### Worker Previews を有効にしてつなぐ

2026年12月に、別のサブパッケージの Worker を、Worker Previews を有効にしてつないだ（cf 1.0.0）。
手順は上と同じで、先に `wrangler deploy` で Worker を作り、`cf workers scripts search --name <Worker 名>` の
`id` をタグとして使った。今回は `production_settings`・`previews_base_config` の両方に `environment_variables`
（`{"SKIP_DEPENDENCY_INSTALL":{"value":"true","is_secret":false}}`）を入れて、作成の本文だけで通った。

**本文に `"previews_enabled": true` を入れても、作成直後は `false` のままだった。** `previews_base_config` は
保存されているので、`migrate-to-previews` で Previews に切り替えた。ダッシュボードの「Worker Previews への
切り替え」と同じく、元に戻せない。

```sh
cf builds workers migrate-to-previews <タグ> --deploy-command "pnpm run preview" --dry-run
cf builds workers migrate-to-previews <タグ> --deploy-command "pnpm run preview" --force
cf builds workers get <タグ>   # previews_enabled が true になったか
```

### 手でビルドを起動すると、どのブランチでも本番にデプロイされる

プレビューを確かめるつもりで `cf builds create <タグ> --branch <機能のブランチ>` を実行したら、本番の
トリガー（本番の Deploy command の `pnpm run deploy`）でビルドされ、そのブランチの中身が本番に
デプロイされた。ビルドの詳細の `trigger` を見ると、`branch_includes` が `main` の本番のトリガーだった。

- プレビューは、本番以外のブランチへの git の push でしか作られない（push のたびにブランチごとのトリガーができる）。
  プレビューを確かめたいときは、手でビルドを起動せず、ブランチに push する。
- 誤って本番に出たときは、`wrangler deployments list` で前の版を確かめて `wrangler rollback` で戻す。

```sh
wrangler deployments list
wrangler rollback <前の版の ID> --message "<戻す理由>" --yes
```

## Worker Previews に必要な wrangler のバージョン

Worker Previews には wrangler 4.135.0 以上が必要で、ビルドではプロジェクトの依存の wrangler が使われる。
サブパッケージ側の `package.json` の指定が古いままになっていないか確かめる。

`wrangler preview` には `--dry-run` がない。設定が読めるかどうかは `wrangler deploy --dry-run` で
確かめられるが、表示されるのは本番のバインディングだけなので、プレビューのバインディングは
最初のプレビューのビルドのログで確かめる。

## 本番を workers.dev に出さずにプレビューだけ作る

カスタムドメインだけで公開していて、`workers_dev: false`・`preview_urls: false` にしている Worker でも、
`workers_dev: false`・`preview_urls: true` の組み合わせにできる。プレビューの URL は
`<プレビュー名>-<Worker 名>.<サブドメイン>.workers.dev` になる。

ただし、`preview_urls: true` にすると、バージョンごとの URL（本番と同じバインディングで動く）も作られる。
wrangler も、この組み合わせのときに「Worker を意図せず公開しないよう、Preview URLs も無効にしたほうがよい」と
警告を出す（対話的でない環境では出ない）。

アプリの中で認証しない管理画面のような Worker では、URL を有効にする前に Access で保護しておく。

- アカウント全体の Workers の Access（Protect all Workers）は、ほかの Worker の利用者も許可している
  ことがあるので、それだけに頼らない。
- Worker 単位の Access（Worker の Access タブ → Protect this Worker behind Access）に、
  その Worker を使ってよい人だけを許可するポリシーを付ける。All traffic なら Worker の routes・
  カスタムドメイン・workers.dev・プレビューをまとめて、Previews only ならプレビューの URL だけを保護する
  （Zero Trust では destination が `preview_worker` の Self-hosted アプリケーションになる）。
  カスタムドメインに別の Self-hosted アプリケーションがあるなら Previews only でよい。
- ダッシュボードで選べるポリシーは Cloudflare account と Email domain だけ。細かく決めたいときは、
  作られた Access アプリケーションを Zero Trust で開いてポリシーを付け替える。

`preview_urls` は `wrangler deploy` のときだけ反映されるので、Git 連携なら本番のブランチに
マージした時点で URL が有効になる。**Access の設定はマージより前に済ませておく。**

## Access の優先順位

より具体的な設定が先に評価される。

1. ホスト名やパスで作った Self-hosted アプリケーション
2. Worker 単位の Access
3. アカウント全体の Workers の Access

具体的な設定を消すと、その下の広い設定が見えるようになる点に注意する。
カスタムドメインに Self-hosted アプリケーションを作っていれば、本番のドメインはそちらが優先され、
workers.dev のプレビューやバージョンの URL は Worker 単位の Access で守られる。

## 確かめること

URL を有効にしたら、次を確かめる。Worker 単位の Access を **Previews only** で付けた状態で、
ログインしていない `curl` からプレビューの URL・デプロイの URL・本番のカスタムドメインを開くと、
どれも Access のログイン画面へ 302 でリダイレクトされた（2026年11月に確認）。

- ログインしていないブラウザで、本番・プレビュー・デプロイの URL を開くと Access のログイン画面が出る。
- 許可していないアカウントで認証すると拒否される。
- プレビューのビルドログで、バインディングがプレビュー用のリソースを指している。
