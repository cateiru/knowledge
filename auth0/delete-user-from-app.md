# アカウントの削除のときに、アプリから Auth0 のユーザーを消す

Web アプリにアカウントの削除を足したとき、Auth0 に残るユーザー（メールアドレス）もアプリから消すようにした（2026年12月、無料プラン）。`fetch` だけで書き、SDK は使っていない。

モックしたテストのあと、本番のテナントでもテスト用のアカウントを 1 つ削除して、消えることを確かめた（2026年12月）。

## 権限を付ける

Management API のトークンは、Client Credentials で受け取る。ログインに使っている Regular Web Application に、そのまま権限を足した。

```hcl
resource "auth0_client" "app" {
  # ...
  grant_types = ["authorization_code", "client_credentials"]
}

resource "auth0_client_grant" "app_management_api" {
  client_id = auth0_client.app.id
  audience  = "https://${var.auth0_domain}/api/v2/"
  scopes    = ["read:users", "delete:users"]
}
```

- 権限は、探すための `read:users` と、消すための `delete:users` だけにする
- 専用の Machine to Machine のアプリケーションに分けることもできる。分けるとシークレットが 1 組増える。同じ Worker に両方のシークレットを置くなら、片方だけが漏れることは考えにくいため、分けなかった
- 設定を適用する前にコードを出すと、トークンを受け取れずに失敗する。そのときに、アプリのデータを何も消さないようにしておく

## 消す流れ

1. `POST https://<tenant>/oauth/token` に `grant_type=client_credentials`・`audience=https://<tenant>/api/v2/` を送る
2. `GET /api/v2/users-by-email?email=...` で探す
3. 使っている接続（パスワードレスなら `email`）のユーザーだけを、`DELETE /api/v2/users/<user_id>` で消す

注意すること：

- `users-by-email` は、大文字・小文字を区別する。Auth0 はメールアドレスを小文字で保存するため、小文字にしてから探す（ドキュメントにある）
- `user_id` には `|` が入る（`email|...`）。`encodeURIComponent` を通す
- 見つからないときは成功にする。前の操作が途中で失敗して、もう消えていることがある
- 例外のメッセージに、メールアドレスや応答の本文を入れない。ログに残る
- `AbortSignal.timeout()` で待つ時間に上限を付ける

## 自分の DB より先に消す

Auth0 → 自分の DB の順にする。理由は [家族やチームでデータを共有するサービスに、アカウントの削除を作る](../web/account-deletion-with-shared-data.md) の「消す順番」に書いた。

## 本番で確かめる

権限を足す plan は、アプリケーションの `grant_types` の変更と、`auth0_client_grant` の追加だけになった（`1 to add, 1 to change, 0 to destroy`）。どちらも足すだけなので、適用したあともログイン画面はそのまま開いた。

削除できたかは、テナントのログの種類（`type`）でわかる。Auth0 CLI で、個人の情報が入る項目を除いて読める。

```sh
auth0 api get "logs" -q "per_page=100" -q "fields=type,date,client_name" -q "include_fields=true"
```

| 種類 | 意味 |
| --- | --- |
| `seccft` | Client Credentials でトークンを受け取れた（`feccft` は失敗） |
| `sdu` | ユーザーを消せた（`fdu` は失敗） |

- `seccft` のすぐあとに `sdu` が並んでいれば、アプリからの操作で消えている
- 同じメールアドレスでログインし直す**前に**確かめる。パスワードレスでは、ログインし直すとユーザーが作り直されるため、一覧を見ただけでは、消えたのか残っていたのかがわからなくなる
- 自分の DB も、件数だけを返すクエリで見る（削除の印が付いたユーザーにひも付くセッション・所属・通知が 0 件、など）。メールアドレスを読まずに確かめられる
