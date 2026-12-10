# Cloudflare の Resource Tagging のタグを OpenTofu で付ける

OpenTofu（Terraform）で管理している D1・R2・Access のアプリケーションに、`managed-by=opentofu` のようなキーと値のタグを付けたときのメモ（2026年12月）。

## Resource Tagging とは

Cloudflare の [Resource Tagging](https://developers.cloudflare.com/resource-tagging/) は、リソースにキーと値のタグを付ける機能。2026年4月に公開ベータになった。タグはリソースの設定とは別に保存され、ダッシュボードや API（`?tag=managed-by=opentofu` など）で絞り込める。

Access のアプリケーションの `tags`（`cloudflare_zero_trust_access_application` の属性）は、名前だけを持つ「Access のタグ」という別の機能で、これとは関係がない。

## プロバイダにリソースがない

2026年12月の時点で、cloudflare プロバイダ（5.29.0、最新の 5.30.0、GitHub の main）にタグのリソースはない。API リファレンスの各操作にも「This operation is not implemented in Terraform.」と書かれている。

プロバイダのスキーマは次のように調べた。名前や属性に `tag` を含むものを探しても、Resource Tagging のものは見つからなかった。

```sh
tofu providers schema -json > schema.json
python3 -c '
import json
p = list(json.load(open("schema.json"))["provider_schemas"].values())[0]
for name in sorted(p["resource_schemas"]):
    if "tag" in name: print(name)
'
```

## API

| 操作 | メソッドとパス |
| --- | --- |
| 付ける（今のタグを丸ごと置き換える） | `PUT /client/v4/accounts/<account_id>/tags`（本文は `{"resource_type", "resource_id", "tags": {...}}`） |
| 読む | `GET /client/v4/accounts/<account_id>/tags?resource_type=...&resource_id=...` |
| 外す（全部） | `DELETE /client/v4/accounts/<account_id>/tags?resource_type=...&resource_id=...`（クエリで渡す） |
| タグの付いたリソースの一覧 | `GET /client/v4/accounts/<account_id>/tags/resources?tag=<キー>=<値>` |

確かめたこと・気をつけること:

- `resource_type` は D1 が `d1_database`、R2 が `r2_bucket`、Access のアプリケーションが `access_application`。`resource_id` は D1 が UUID、Access のアプリケーションがその ID。R2 はほかの ID がないのでバケットの名前にした（ドキュメントには書かれていない）。
- Access の再利用可能なポリシーは対象外。`access_application_policy` はゾーン単位の API で、アプリケーションに紐づくポリシー用。
- Email Service（Email Sending）の送信ドメインも対象外（2026年12月の[対応するリソースの種類](https://developers.cloudflare.com/resource-tagging/reference/resource-types/)の一覧に、メールに関する種類がない）。送信ドメインの DNS レコードは `dns_record` として付けられるが、Email Service が作って持つもので OpenTofu では管理していないため、`managed-by` のタグは付けなかった。
- キーに空白は使えない（Unicode の英数字と `_` `.` `-` だけ）。`managed by` ではなく `managed-by` にする。
- GET は、存在しない `resource_id` を渡しても 200 で空のタグを返した。GET では `resource_id` の形式が正しいかを確かめられない。付けたあとに一覧の API で確かめる。
- API トークンの権限は「Tag Write」「Tag Read」（アカウント）。権限グループの名前は `cf user tokens permission-groups list` で調べた。
- Cloudflare CLI（`cf`）では `cf tags account-resources get`・`update`・`delete` で操作できる。一覧は `cf tags resources list --tag <キー>=<値>`。2026年12月の初めには `cf account-tags get` などの名前だったが、同じ月のうちに使えなくなっていた（`Unknown commands`）。

## terraform_data と local-exec で付ける

タグのためにプロバイダ（汎用の REST API のプロバイダなど）を足すと、サプライチェーンの確認の対象が増える（[Terraform とプロバイダのバージョンを固定して、取得物をハッシュで照合する](../terraform/pin-versions-supply-chain.md)）。そこで、組み込みの `terraform_data` を作るときに、`local-exec` で API を curl で呼んだ。

```hcl
locals {
  tagged_resources = {
    d1_main = {
      resource_type = "d1_database"
      resource_id   = cloudflare_d1_database.main.uuid
      tags          = { "managed-by" = "opentofu", environment = "production" }
    }
    # ...
  }
}

resource "terraform_data" "resource_tags" {
  for_each = local.tagged_resources

  # 値が変わると作り直しになり、provisioner がもう一度 PUT する
  triggers_replace = {
    account_id    = var.account_id
    resource_type = each.value.resource_type
    resource_id   = each.value.resource_id
    tags          = each.value.tags
  }

  # API トークンはコマンドラインに出さないよう、Authorization ヘッダーを標準入力から渡す
  provisioner "local-exec" {
    command = <<-EOT
      printf 'Authorization: Bearer %s\n' "$CLOUDFLARE_API_TOKEN" |
        curl -sS --fail-with-body -X PUT -H @- -H 'Content-Type: application/json' \
          --data "$TAGS_BODY" "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/tags"
    EOT
    environment = {
      ACCOUNT_ID = self.triggers_replace.account_id
      TAGS_BODY = jsonencode({
        resource_type = self.triggers_replace.resource_type
        resource_id   = self.triggers_replace.resource_id
        tags          = self.triggers_replace.tags
      })
    }
  }
}
```

- `curl -H @-` は、ヘッダーを標準入力から読む。`printf` はシェルの組み込みなので、トークンがどのプロセスの引数にも出ない。`CLOUDFLARE_API_TOKEN` はプロバイダと同じ環境変数を `local-exec` が引き継ぐ。
- HCL の heredoc の中では `${` が補間になるので、シェルの変数は `$NAME` のように波かっこなしで書く。
- `--fail-with-body` で、HTTP のエラーのときに curl が 0 以外で終わる（curl 7.76 以降）。

偽の curl（引数を記録するだけのスクリプト）を `PATH` の先頭に置き、Cloudflare に触れない小さな構成で動きを確かめた。

- 作るときに PUT する。2 回目の plan は差分なし。
- `triggers_replace` の値（タグなど）を変えると作り直しになり、もう一度 PUT する。
- PUT が失敗すると、その `terraform_data` が tainted になり、次の apply で PUT をやり直す。
- `for_each` から外すと、何も呼ばずに state から消える。
- `tofu apply -replace='terraform_data.resource_tags["d1_main"]'` で付け直せる。

## destroy 時の DELETE は入れなかった

最初は `when = destroy` の `local-exec` で DELETE する案にしたが、やめた。作り直しは既定で「消す → 作る」の順なので、タグを変えるたびに DELETE → PUT になる。PUT が失敗すると、タグが空のまま残る。PUT はタグを丸ごと置き換えるので、作り直しの前に DELETE する必要もない。

管理をやめるときは、`cf tags account-resources delete` で手でタグを外す。

## リソースを消してもタグは残る

2026年12月に、タグを付けた Access のアプリケーションを OpenTofu で削除した（リソースのブロックごと消して apply）。そのあとも、タグの付いたリソースの一覧（`cf tags resources list --tag managed-by=opentofu`）に、消したアプリケーションが前の名前のまま出続けた。Access のアプリケーションの一覧からは消えていた。

リソースを消すときは、apply のあとに一覧を確かめ、残っていれば手で外す。

```sh
cf tags account-resources delete --resource-type access_application --resource-id <ID> --force
```

`--force` を付けないと「This permanently deletes the resource. Continue?」と聞かれ、対話のない環境では中止される。ただ、送るのはタグの API（`DELETE /accounts/<account_id>/tags?resource_type=...&resource_id=...`）だけで、リソースそのものは消えない。送る内容は `--dry-run` で確かめられる。

## この方法の弱点

- ダッシュボードや API でタグを変えても、plan では差分にならず、apply でも戻らない。apply のあとに一覧の API で確かめ、ずれていたら `-replace` で付け直す。
- PUT は丸ごと置き換えるので、ダッシュボードで足したタグも、作り直しのときに消える。タグを足すときも設定に書く。
