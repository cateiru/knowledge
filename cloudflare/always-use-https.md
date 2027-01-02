# Workers の静的アセットを http から https へ転送する（Always Use HTTPS）

2027年1月に、Workers の静的アセットで配信しているサイトが `http://` のまま 200 を返していたのを直したときに確かめたこと。

## ゾーンの設定で転送する

静的アセットは Worker のコードを通らずに配信されるので、Worker の中で転送を書いても、そのページには効かない。
ゾーンの設定の Always Use HTTPS（`always_use_https`）を有効にする。このときは既定値の `off` のままだった。

`cf` コマンドでは、今の値と送る内容を確かめてから変える。

```sh
cf zones settings get always_use_https --zone <ゾーン名>
cf zones settings edit always_use_https --zone <ゾーン名> --body '{"value":"on"}' --dry-run
cf zones settings edit always_use_https --zone <ゾーン名> --body '{"value":"on"}'
```

- ゾーン全体に効くので、サブドメインのサイトも転送される。http のまま使っているサブドメインがないかを先に確かめる。
- 変更してすぐに 301 になった。パスとクエリはそのまま引き継がれる。

```sh
curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' 'http://<ホスト名>/path?a=1'
```

## OpenTofu でも管理しているとき

プロバイダ v5 では `cloudflare_zone_setting` で、設定を 1 つずつ管理できる。

```hcl
import {
  to = cloudflare_zone_setting.always_use_https
  id = "<ゾーン ID>/always_use_https"
}

resource "cloudflare_zone_setting" "always_use_https" {
  zone_id    = "<ゾーン ID>"
  setting_id = "always_use_https"
  value      = "on"
}
```

先に `cf` で有効にした場合、state にはまだ入っていない。次の apply で取り込むだけになり、値の変更は出なかった（`Plan: 1 to import, 0 to add, 0 to change, 0 to destroy.`）。
API トークンには Zone Settings の権限が要る。

state を手元のファイルに置いている場合は、state のないマシンで apply しない。`import` ブロックがあると通ってしまい、state が 2 つに分かれる。
