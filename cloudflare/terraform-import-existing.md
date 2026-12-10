# 既存の Cloudflare の構成を Terraform に取り込む（cloudflare provider v5）

ダッシュボード・wrangler・Cloudflare CLI で作った Cloudflare のリソースを、Terraform の `import` ブロックで取り込んだときの記録（2026年12月、Terraform 1.15.9・cloudflare/cloudflare 5.29.0）。
目標は「初回の plan が取り込みだけで、変更が 0 件」になること。ここに書いた差分は、どれも実際の plan で出たもの。

## 何を Terraform に入れるか

- Worker 本体・カスタムドメイン（とそれが作る読み取り専用の DNS レコード）・バインディング・Cron・シークレットは入れない。wrangler（Workers Builds）がデプロイのたびに書き換えるため、二重に管理すると衝突する。
- D1・R2 の入れ物、Access のアプリケーション・ポリシーのように、wrangler が参照するだけのものを入れる。D1・R2 は `lifecycle { prevent_destroy = true }` を付ける。
- Access のアプリケーションも `prevent_destroy` を付けるとよい。作り直すと ID と AUD（Application Audience Tag）が変わり、SaaS の OIDC アプリなら Client ID・Client secret も変わってログインできなくなる。
- Workers Builds の設定（ビルドコマンド・Build watch paths）は、5.29.0 にリソースがないので入れられない。
- アカウントをほかのプロジェクトと共有しているなら、共有の IdP・再利用可能なポリシー・Zero Trust の組織は管理せず、参照するだけにする。

## 実際に出た差分と直し方

### Worker の ID を名前から引けない

Access の Worker 単位のアプリケーション（`destinations` の `type = "preview_worker"`）は、`worker_id` に Worker のタグ（32 桁の 16 進数）を書く。
`data "cloudflare_worker"` は `worker_id` に名前を渡せるが、そのときの `id` は名前のままで、タグは返らない（`worker_id = "<タグ>" -> "<名前>"` の差分になった）。

一覧の `data "cloudflare_workers"` なら、`result[].id` がタグなので、名前で引き直す。`subdomain.preview_url_suffix`（`-<Worker 名>.<サブドメイン>.workers.dev`）も取れるので、プレビューの URL をリポジトリに書かずに組み立てられる。

```hcl
data "cloudflare_workers" "all" {
  account_id = var.account_id
}

locals {
  workers_by_name = { for worker in data.cloudflare_workers.all.result : worker.name => worker }
  app_worker      = local.workers_by_name["<Worker 名>"]
  # local.app_worker.id がタグ
  # "https://*${local.app_worker.subdomain.preview_url_suffix}/login/callback" がプレビューの Redirect URL
}
```

### D1 がいつまでも「更新」になる

`cloudflare_d1_database` を `name` だけで書くと、取り込みなのに `update in-place` になり、`file_size`・`num_tables`・`version` が `(known after apply)` になった。前後の値は同じだった。
`read_replication` を書くと消えた。

```hcl
resource "cloudflare_d1_database" "main" {
  account_id = var.account_id
  name       = "<D1 の名前>"

  read_replication = {
    mode = "disabled"
  }
}
```

### Access のアプリケーションの「false」と「書かない」は別物

`enable_binding_cookie`・`http_only_cookie_attribute`・`options_preflight_bypass`・`auto_redirect_to_identity`・`allow_authenticate_via_warp` は、API の値に合わせて `false` も明示する。
逆に、API が値を返さない `allowed_idps` に `[]` を書くと `+ allowed_idps = []` の差分になったので、書かない。

まず API の値（`cf zero-trust access applications list` など。ポリシーの中身はメールアドレスを含むので出力から除く）を見て、それに合わせて書く。
`allowed_idps`・`tags` は集合なので順番は問わないが、`saas_app.redirect_uris`・`scopes`・`grant_types`・`destinations`・`policies` はリストなので、API の順番に揃える。

### ポリシーの空の `connection_rules`

ダッシュボードで作った再利用可能なポリシーに、中身のない `connection_rules = { rdp = {} }` が付いていて、書かないと「消す」差分になった。差分を出さないなら、そのまま書く。

```hcl
connection_rules = {
  rdp = {}
}
```

### メールアドレスの変数を sensitive にすると、取り込みでも「更新」になる

ポリシーの `include` に `sensitive = true` の変数を使うと、取り込みの plan で `~ include = (sensitive value)` の更新が出る。plan に `The value is unchanged.` と出ていて、`terraform show -json` でも `before` と `after` は同じで、機密の印が付くだけ。
apply すると同じ内容でポリシーを更新する。避けるには sensitive を外すしかないが、そうすると plan にメールアドレスが出るので、この差分は受け入れた。

同じ設定を OpenTofu 1.13 に移して plan すると、この更新は出ず、取り込みだけになった（[Terraform で書いた設定を OpenTofu に移す](../terraform/migrate-to-opentofu.md)）。

## 非公開の値を state に入れない

- 共有のポリシー・IdP を `data "cloudflare_zero_trust_access_policies"` などの一覧で引くと、ほかのプロジェクトのポリシーの対象（メールアドレス）や IdP の設定まで state に入る。ID を変数で直接渡す。
- state・`-out` で保存した plan・`terraform show -json` には、sensitive の値も平文で入る。コミットしない。
- plan の出力にはアカウント ID が出る。PR などに貼るのは `Plan: ...` の行までにする。

## 書き込みで管理しないほうがよいもの

Bot Fight Mode は、`cloudflare_bot_management` で書き込みまで管理すると、5.29.0 は更新のたびにほかのボット対策の項目もまとめて送る（Codex にプロバイダの実装を読んでもらって分かったこと。実際の送信は試していない）。
無効であることだけを守りたいなら、`check` ブロックで読み取って確かめるだけにする。有効になっていれば plan・apply で警告が出る。

```hcl
check "bot_fight_mode_disabled" {
  data "cloudflare_bot_management" "main" {
    zone_id = data.cloudflare_zone.main.zone_id
  }

  assert {
    condition     = data.cloudflare_bot_management.main.fight_mode == false
    error_message = "Bot Fight Mode が有効になっています。"
  }
}
```

`check` の中のデータソースは、ほかに変更がある plan では「apply のときに読む」に回された（初回の取り込みの plan ではそうなった）。

## 手元で plan するときのトークン

Cloudflare CLI（`cf`）で OAuth でログインしていれば、その OAuth のトークンを `CLOUDFLARE_API_TOKEN` に入れても、プロバイダは動いた（Bearer として送られる）。トークンは期限が切れるので、先に `cf auth whoami` などで更新しておく。
ただし OAuth のトークンは権限が広いので、継続して使うなら必要な権限だけの API トークンを作る。

## 取り込みのあと

- `import` ブロックは消さずに残しておくと、state を失っても plan・apply で取り込み直せる。別のアカウントに一から作るときは消す。
- リソースのブロックごと消すと `prevent_destroy` も効かなくなり、apply で削除される。管理から外すだけなら `removed` ブロックで `lifecycle { destroy = false }` を書く。
