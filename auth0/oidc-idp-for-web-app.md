# Auth0 を Web アプリのログイン（OIDC の IdP）にする

自前の Web アプリ（Next.js on Cloudflare Workers）のログインを、Cloudflare Access の SaaS OIDC アプリから Auth0 に切り替えたときのメモ（2026年12月）。
Auth0 の設定は Auth0 CLI で作り、あとから OpenTofu に取り込んだ（[既存の Auth0 の設定を OpenTofu に取り込む](opentofu-import-existing-tenant.md)）。
メールの文面と言語は [Auth0 の無料プランでのメールの文面・言語と、Custom Email Provider での確かめ方](free-plan-emails.md) を参照。

## 構成

- アプリケーションは Regular Web Application。認可コードフロー + PKCE で、トークンエンドポイントの認証は `client_secret_post`
- discovery の URL は `https://<tenant>.<region>.auth0.com/.well-known/openid-configuration`。アプリの環境変数にはドメインだけを入れ、URL はコードで組み立てた
- ログイン画面は New Universal Login の Identifier First（先にメールアドレスだけを聞く）
- 接続は、最終的にパスワードレスの `email`（メールに届く 6 桁のコード）だけにした
  - 最初はデータベース（パスワード・パスキー）・`google-oauth2`・`email` の 3 つで、アプリのボタンも「ログイン・新規登録」と「メールに届くコードでログイン」の 2 つにした
  - 入り口が 2 つあると分かりにくいため、ボタンを 1 つにして `email` 接続だけにした（次の「ハマりどころ」）
  - Google は、本番用の OAuth クライアントを管理する手間を避けるためにやめた。Auth0 の開発用のキーのままでは、本番ではログイン画面に警告が出る
- 本番用と、ローカル開発（`http://localhost:3000`）用のアプリケーションを分けた。本番のアプリケーションの Callback URL・Logout URL に `localhost` を入れないため

## Auth0 CLI で設定する

Auth0 CLI はエージェントから使うと JSON で出力する。Management API の任意のエンドポイントは `auth0 api` で呼べる。

```sh
auth0 login
auth0 api get "connections?strategy=auth0"
auth0 api patch "connections/<connection-id>" --data @options.json
```

`auth0 login` は device flow で、既定で要求する権限にクライアント・接続・テナントの設定・ログイン画面・攻撃の対策・メールの送信とテンプレートの読み書きが入っている。
ほかの API（トリガーなど）を使うときは `auth0 login --scopes read:triggers,update:triggers` のように足す。

`auth0 api delete` は確認を求めるため、エージェントから呼ぶときは `--force` を付ける。

## ハマりどころ

### パスキーとメールのコードは、無料プランでは 1 つの流れにできない

データベースの接続でパスワード・パスキーと一緒にメールの OTP を使う機能（Passwordless Authentication on Database Connections）は、Early Access だった。ドキュメントでは、サポートに連絡して有効にしてもらう。Auth0 の担当者はコミュニティで、無料プランではサポートのチケットを出せず、Early Access の機能も有効にできないと答えていた。

2026年12月に無料プランのテナントで、Management API で接続を作って確かめた。

- `options.authentication_methods.email_otp` を有効にすると、400 で拒否された

  ```text
  OTP authentication methods feature is not supported for this connection.
  ```

- `options.attributes.email.identifier.default_method` を指定しても、400 で拒否された

  ```text
  Default method for identifiers is not supported for this connection.
  ```

- その 2 つを外し、`options.attributes.email.verification_method` を `otp` にした接続は作れた。新規登録でメールアドレスを入れると、6 桁のコードでメールアドレスを確かめる画面（`/u/email-identifier/challenge`）が出た。ただし、ログインにはパスワード（またはパスキー）が要り、パスキーを使う接続はパスワードも有効にしておく必要がある

結局、パスワード・パスキーをやめて、パスワードレスの `email` 接続だけにした。アプリのボタンは 1 つで、`/authorize` に `connection=email` を付けて直接開く。はじめてのメールアドレスでもそのまま Auth0 のユーザーが作られるため、ログインと新規登録を分けなくてよい（接続の `disable_signup` が `false` のとき）。

接続を消すとその接続のユーザーも消えるため、消す前に `auth0 api get 'users?q=identities.connection%3A%22<connection-name>%22&search_engine=v3'` でユーザーがいないことを確かめた。

### パスキーはパスワードのあるデータベースの接続にしか作れない

最終的にパスキーはやめたが、試したときのメモ。パスキーだけの接続にはできず、データベースの接続でパスワードと一緒に有効にした。ログイン後に「パスキーを作成」を勧める画面が出る（「パスキーなしで続行」で飛ばせる）。

`/authorize` に `login_hint` を渡すと、ログイン画面に「パスキーを使用して続行する」が出なくなった。メールアドレスを先に入れておく使い方はやめた。

### `email_verified` が `true` でなければログインさせない

だれでも登録できるようにすると、他人のメールアドレスでパスワードの接続に登録できる。アプリのユーザーをメールアドレスで結びつけているなら、確認前のメールアドレスでログインさせると乗っ取りになる。
ID トークンの `email_verified` が真偽値の `true` のときだけ通し、文字列の `"true"` や項目なしも拒否した。

パスワードレスの `email` 接続だけにすると、コードを入れた時点で `email_verified` が `true` になるため、今は拒否されることはない。ほかの接続を足したときに備えて、確かめる処理は残した。

### ログアウトは `/v2/logout` を使う

アプリのセッションを消すだけだと、Auth0 のセッションが残る。次にログインのボタンを押すと同じアカウントで自動的にログインしてしまい、別のアカウントに切り替えられない。

```text
https://<tenant>.<region>.auth0.com/v2/logout?client_id=<client-id>&returnTo=<url-encoded-return-url>
```

`returnTo` はアプリケーションの Allowed Logout URLs に登録したものでなければ 400 になる。
`/oidc/logout` は、`id_token_hint` を渡さないと確認の画面を出す。ID トークンを保存しないアプリでは `/v2/logout` のほうが使いやすい。

### 無料プランでできないこと

2026年12月時点の料金表（<https://auth0.com/pricing>）では、無料プランは次の対象外。

- メールの文面の変更（料金表の「Email Workflow」）。Auth0 の担当者もコミュニティで「文面の変更には有料プランが必要」と答えている
- 漏えいしたパスワードの検出（Professional から）
- パスワードの規則のうち、辞書・プロフィールの値を使った検査（API で有効にしようとすると `password-advanced-options` の 403）
- メールのテンプレートの `resultUrl`（Enterprise だけ。403）

新しいテナントは、しばらく有料の機能を試せる期間になっている。この間は、日本語のテンプレートの作成や漏えいしたパスワードの検出の有効化が API で通った。期間が終わると効かなくなる見込み（まだ確かめていない）。

### 組み込みのメールの送信はテスト用

Auth0 の組み込みの送信は、差出人が `no-reply@auth0user.net`、テナント全体で毎分 10 通まで、作ったテンプレートも使われない。本番では自前の SMTP を設定する（[Cloudflare Email Service の SMTP から Auth0 のメールを送る](../cloudflare/email-service-smtp-for-auth0.md)）。

## ローカルで確かめる

ローカル開発用のアプリケーションの値を dev サーバーの環境変数に入れ、Playwright でログイン画面を操作して確かめた。

- 確認済みのテストユーザーと未確認のテストユーザーを Management API で作り、前者はログインでき、後者は確認を促す画面に戻ることを確かめた
- パスキーを勧める画面は「パスキーなしで続行」を押して進める
- ログアウトのあと、もう一度ログインのボタンを押すと、自動でログインせずに Auth0 のログイン画面が出ることを確かめた
- 確かめ終わったら、テストユーザーを Auth0 とアプリの DB の両方から消し、環境変数を元に戻す
