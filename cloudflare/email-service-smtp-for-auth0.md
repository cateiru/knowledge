# Cloudflare Email Service の SMTP から Auth0 のメールを送る

Auth0 のメール（メールアドレスの確認・パスワードの再設定・ログインのコードなど）を、Cloudflare Email Service（Email Sending、2026年12月時点でベータ）の SMTP から、自分のドメインの差出人で送る設定のメモ。
設定は OpenTofu で書き、plan まで確かめた。**実際に Auth0 から送れるかは、まだ確かめていない**（下の「ポート」）。

## SMTP の設定値

| 項目 | 値 |
| --- | --- |
| ホスト | `smtp.mx.cloudflare.net` |
| ポート | `465`（暗黙の TLS。Cloudflare はこのポートでしか受けない） |
| 認証 | `PLAIN` か `LOGIN` |
| ユーザー名 | `api_token`（この文字列そのもの） |
| パスワード | 「Email Sending: Edit」の権限を持つ Cloudflare の API トークン |

API トークンの権限グループの名前は `Email Sending Write` で、範囲はアカウント。ゾーン単位には絞れない。
同じアカウントで送信ドメインにしたほかのドメインからも送れてしまうため、メールの送信専用のトークンを作り、ほかの用途と使い回さない。

```sh
cf user tokens permission-groups list | jq -r '.[] | select(.name|test("Email Sending")) | .name'
```

## ポート

Auth0 の公式ドキュメント（カスタムの SMTP の設定）には、よく使うポートとして 25・587 しか書かれていない。465 が使えるとする記事は第三者のものしか見つからなかった。
Auth0 の要件（LOGIN 認証・TLS 1.2 以上・公的な CA の証明書）は Cloudflare 側で満たしている。設定したら、ダッシュボードのテスト送信と、実際の登録・再設定・コードのメールで確かめる。

## 送信ドメイン

OpenTofu の Cloudflare プロバイダ（5.29.0）では `cloudflare_email_sending_subdomain` で作れる。ゾーンの頂点（`example.com`）もそのまま `name` に書ける。

```hcl
resource "cloudflare_email_sending_subdomain" "main" {
  zone_id = data.cloudflare_zone.main.zone_id
  name    = "example.com"

  # 送ったメールの中身を Activity log に残さない
  preview_enabled = false
}
```

`preview_enabled`（ダッシュボードの「Email preview」）は、新しい送信ドメインでは最初から有効で、送ったメールの中身を約 7 日 Activity log に残す。
ログインのコードやパスワードの再設定のリンクが入るので、認証のメールでは切った。

### DNS レコード

送信ドメインにすると、Email Service が次の DNS レコードを作る（ダッシュボードの手順の説明より）。作られるレコードは、作る前に `preview` で読み取りだけで確かめられる。

- `cf-bounce.<domain>` の MX 3 つと SPF（`v=spf1 include:_spf.mx.cloudflare.net ~all`）
- `cf-bounce._domainkey.<domain>` の DKIM
- `_dmarc.<domain>` の DMARC（`v=DMARC1; p=reject;`）。DMARC のレコードがまだないときだけ作り、あれば変えない

```sh
cf email-sending subdomains preview --zone <domain> --name <domain>
```

API（OpenTofu）で作ったときにもこれらが自動で作られるかは、ドキュメントからは読み取れなかった。作ったあとで状態を確かめ、足りなければ直す。

```sh
cf email-sending subdomains list --zone <domain>
cf email-sending subdomains dns status <subdomain-id> --zone <domain>
cf email-sending subdomains dns fix <subdomain-id> --zone <domain>
```

これらのレコードは Email Service が持つものなので、OpenTofu の `cloudflare_dns_record` では管理しない。

## Auth0 側

`auth0_email_provider` で SMTP を設定する。パスワードは `sensitive` の変数で渡す（state には平文で入る）。

```hcl
resource "auth0_email_provider" "this" {
  name                 = "smtp"
  enabled              = true
  default_from_address = "noreply@example.com"

  credentials {
    smtp_host = "smtp.mx.cloudflare.net"
    smtp_port = 465
    smtp_user = "api_token"
    smtp_pass = var.cloudflare_email_api_token
  }
}
```

差出人に表示名を付けたいときは、メールのテンプレートの `from` に `表示名 <noreply@example.com>` の形で書く。パスワードレスの email 接続の差出人は、接続の `options.from` に書く。

## 送る順番

1. 送信ドメインを作り、DNS レコードがそろったことを確かめる
2. メールの送信専用の API トークンを作る
3. Auth0 の SMTP を設定する
4. テスト送信し、受け取ったメールのヘッダーで SPF・DKIM・DMARC が `pass` になっていることを確かめる

送信の上限はアカウントごとに決まっていて、2026年12月時点で使ったアカウントでは 1 日 200 通だった（Workers の Paid プランでは月 3,000 通まで料金に含まれる）。
