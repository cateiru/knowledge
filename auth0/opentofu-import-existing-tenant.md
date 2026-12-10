# 既存の Auth0 の設定を OpenTofu に取り込む

Auth0 CLI で作った Auth0 のテナントの設定を、OpenTofu（auth0/auth0 プロバイダ 1.64.0）に取り込んだときのメモ（2026年12月）。
Cloudflare の構成とは別のルートモジュールにし、state も分けた。資格情報（Cloudflare の API トークンと Auth0 の Management API）が違い、片方の plan のためにもう片方を用意しなくて済むようにするため。

## 認証

資格情報は設定ファイルに書かず、環境変数で渡す。`auth0 login` 済みの Auth0 CLI のセッションを使うのが手軽だった。

```sh
auth0 login
export AUTH0_CLI_LOGIN=true
tofu plan
```

プロバイダの `domain` は明示しておく（CLI がログインしているテナントとの取り違えを防ぐ）。

## 取り込み

`import` ブロックで取り込む。ID は次のとおり。

| リソース | ID |
| --- | --- |
| `auth0_tenant` | `tenant`（任意の文字列でよい） |
| `auth0_prompt` | `prompt` |
| `auth0_attack_protection` | `attack_protection` |
| `auth0_client`・`auth0_client_credentials` | Client ID |
| `auth0_connection`・`auth0_connection_clients` | 接続の ID（`con_...`） |
| `auth0_email_template` | テンプレートの名前（`verify_email` など） |

一度も作っていないメールのテンプレートは、API が 404 を返すため取り込めない。新しく作るリソースとして書く。

### `-generate-config-out` はそのまま使えない

`tofu plan -generate-config-out=generated.tf` で設定を書き出させると、空の値が検証に通らず、エラーが大量に出た（`agent_id`・`compliance_level`・`dpop_signing_alg` などが空文字列）。
書き出した内容は、今の値を読むための参考にとどめ、設定は手で書いた。

### 書いた項目だけを管理する

`auth0_tenant`・`auth0_attack_protection` などは、書いていない項目が computed になり、取り込んでも差分にならなかった。
管理したい項目（表示名・ロゴ・言語など）だけを書いて plan し、取り込み以外の差分が出ないことを確かめた。

### データベースの接続は更新すると `options` をまるごと送る

接続の更新（PATCH）は `options` 全体を置き換える。プロバイダは state の値も含めて送るが、無料プランで使えない項目が混ざると拒否されうる。
取り込みの plan でデータベースの接続に差分が出ないように書き、最初の apply で更新が走らないようにした。

### `auth0_connection_clients` はアプリケーションの一覧を丸ごと管理する

`enabled_clients` に書いたものだけが残る。テナントを作ったときにできる Default App が接続に入っていたので、plan では外す差分になった（意図した差分として残した）。

### Google のクライアントシークレットは書き込み専用の項目で渡す

`auth0_connection` の `options_client_secret_wo` は書き込み専用で、state に残らない。`options_client_secret_wo_version` と組で指定する必要があり、片方だけだとエラーになる。

```text
"options_client_secret_wo_version": all of
`options_client_secret_wo,options_client_secret_wo_version` must be specified
```

シークレットを渡さない間（Auth0 の開発用のキーを使う間）は、両方を `null` にする。変数は `ephemeral = true` にした。

```hcl
options_client_secret_wo         = var.google_client_secret
options_client_secret_wo_version = var.google_client_id == null ? null : var.google_client_secret_version
```

書き込み専用の値は、`_wo_version` が変わったときだけ送られる。シークレットを入れ替えるときは番号を 1 つ上げる。

SMTP のパスワード（`auth0_email_provider` の `smtp_pass`）や Client Secret（`auth0_client_credentials` を取り込むと読まれる）は state に平文で入る。state はコミットせず、バックアップするなら暗号化する。

### 消すとユーザーが消えるものに `prevent_destroy` を付ける

接続を消すと、その接続のユーザーも Auth0 から消える。アプリケーションを消すと Client ID・Client Secret が変わる。どちらも `prevent_destroy` を付けた。
ただし、リソースのブロックごと消すと `prevent_destroy` も効かない。管理から外すだけなら `removed` ブロック（`destroy = false`）を書く。

## プロバイダのバージョン

Cloudflare のプロバイダと同じく、1 つのバージョンに固定し、ロックファイルのハッシュを GitHub のリリースと照合した（[Terraform で書いた設定を OpenTofu に移す](../terraform/migrate-to-opentofu.md)）。
auth0/auth0 1.64.0 の配布物は 13 個の zip（darwin の 2 つ、freebsd・linux の 386・amd64・arm・arm64、windows の 386・amd64・arm64）で、OpenTofu のレジストリはそのすべての `h1:` を返す。
