# Auth0 の無料プランでのメールの文面・言語と、Custom Email Provider での確かめ方

Auth0 の無料プラン（Free）のテナントで、認証のメール（パスワードレスのログインのコードなど）を日本語にできるかを調べたときのメモ（2026年12月）。
結論は、無料プランでは文面を変えられず、英語の既定の文面を受け入れた。

## テナントの言語を日本語にしても、メールは日本語にならない

テナントの言語（`enabled_locales`）や `ui_locales` で日本語になるのは、Universal Login の画面だけだった。
ドキュメントにも、言語の設定でメールが訳されるという記述はない。

メールを多言語にするには、文面（テンプレート）を自分で書き、Liquid で言語ごとに分ける。パスワードレスのメールでは `request_language` で分けられる。

```liquid
{% if request_language contains 'ja' %}
ログインのコードは {{ code }} です。
{% else %}
Your verification code is {{ code }}.
{% endif %}
```

## 無料プランでは文面を変えられない

- [料金表](https://auth0.com/pricing)の「Email Workflow」は、無料プランでは対象外（Not available）
- テナントを作ってしばらくは有料の機能を試せる期間で、その間は文面を変えられる。ダッシュボードの表示でも、Email Workflow は試せる期間だけの機能だった
- 2023年に Auth0 の担当者がコミュニティで「メールのカスタマイズには有料プランが必要」と答えている（[スレッド](https://community.auth0.com/t/are-email-workflows-such-as-email-verification-password-resets-and-welcome-messages-free-for-free-users-of-auth0/108941)）。当時のドキュメントにも同じ一文があったが、2026年12月の [Customize Emails](https://auth0.com/docs/customize/email) からは消えていた

試せる期間のあいだだけ日本語になり、期間が終わると英語に変わるのを避けるため、文面は最初から既定のままにした。

### パスワードレスの接続の文面を既定に戻す

パスワードレスの `email` 接続の文面・件名・差出人は、接続の `options.email`（`body`・`subject`・`from`・`syntax`）に入っている。
`options` から `email` を外して更新すると、既定に戻った。

```sh
auth0 api get "connections/<connection-id>" | jq '{options: (.options | del(.email))}' > patch.json
auth0 api patch "connections/<connection-id>" --data @patch.json
```

接続の `options` の更新は、`options` をまるごと置き換える。ほかの項目（`totp`・`disable_signup` など）を落とさないよう、今の値を読んでから必要なところだけ変える。

`options.email` がないときの差出人は、メールの送信の設定（`emails/provider`）の `default_from_address` になった（次の節の方法で確かめた）。
自前の SMTP で送るなら、接続に差出人を書かなくても、送信ドメインのアドレスから送られる。

### 差出人が `@auth0.com` だと既定の文面になる

文面を変えていても、差出人が `@auth0.com` のアドレスだと既定の文面で送られる（[ドキュメント](https://auth0.com/docs/authenticate/passwordless/authentication-methods/email-otp)）。
試したテナントでは、パスワードレスの接続の差出人が `<名前> <root@auth0.com>` のままで、日本語の文面を入れていても、Action に届いた本文は既定の英語だった。

## 組み込みの送信は本番向けではない

メールの送信を設定しないときは、Auth0 の組み込みの送信を使う（[ドキュメント](https://auth0.com/docs/customize/email/smtp-email-providers)）。

- 本番での利用は想定していない
- 文面を変えられず、差出人は `no-reply@auth0user.net` に固定
- テナント全体で毎分 10 通まで（メールの種類によらない）
- 届かないメールが多いと、送信を減らされたり止められたりすることがある

ログインをメールのコードだけにするなら、自前の送信（SMTP か Custom Email Provider）が要る。
自前の SMTP が試せる期間のあとも無料で使えるかは、料金表からは読み取れなかった。

## Custom Email Provider（Action でメールを送る）

メールの送信を `custom` にすると、Auth0 はメールを送る代わりに `custom-email-provider` トリガーの Action を呼ぶ（[ドキュメント](https://auth0.com/docs/customize/email/smtp-email-providers/custom/configure-action)）。
Action の中で、メールの送信サービスの API を呼んで送る。ダッシュボードの表示では、無料プランでも使えそうだった（確かではない）。

Action に渡る `event.notification` の項目は次のとおり（[ドキュメント](https://auth0.com/docs/actions/reference/custom-email-provider/custom-email-provider-event-object)）。

| 項目 | 内容 |
| --- | --- |
| `message_type` | メールの種類。パスワードレスのログインのコードは `verification_code` だった |
| `locale` | 文面を作ったときの言語。ブラウザの `Accept-Language` から `ja-JP` になった |
| `from`・`to`・`subject` | 差出人・宛先・件名 |
| `html`・`text` | 文面に値を当てはめたあとの本文 |

コードやリンクそのものの項目はない。文面を変えられない無料プランでも、既定の英語の `text` からコード（6 桁の数字。ちょうど 1 つだけ入っていた）を取り出し、Action の中で日本語の本文を組み立てて送る、という方法は取れる。
ただし、既定の文面の形に頼るので、取り出せなかったときは Auth0 の本文をそのまま送るようにしておく。

既定の英語の `text` は次の形だった（`<アプリ名>` はアプリケーションの名前）。

```text
Welcome to <アプリ名>! Your verification code is: <コード> If you are having any issues with your account, please contact us through our Support Center . Thanks! <アプリ名>
```

Cloudflare Email Service なら、Action から REST API（`POST https://api.cloudflare.com/client/v4/accounts/<account-id>/email/sending/send`。本文は `to`・`from`・`subject`・`html`・`text` の JSON）で送れる。

## Action でメールの中身を確かめる方法

Action の `api.notification.drop(reason)` は、メールを送らずに失敗として扱い、`reason` をテナントのログに残す（1024 文字まで）。
これを使うと、実際にはメールを送らずに、Auth0 が作るメールの中身を確かめられる。

```js
exports.onExecuteCustomEmailProvider = async (event, api) => {
  const n = event.notification || {};
  const text = n.text || "";
  const info = {
    type: n.message_type,
    locale: n.locale,
    from: n.from,
    codes: (text.match(/\b\d{6}\b/g) || []).length,
    // コードは伏せてから残す
    text: text.replace(/\d/g, "#").replace(/\s+/g, " ").slice(0, 400),
  };
  api.notification.drop("probe " + JSON.stringify(info));
};
```

```sh
# Action を作ってデプロイする（作った直後は status が pending。built になってから deploy する）
jq -n --rawfile code probe.js '{name: "email-probe", supported_triggers: [{id: "custom-email-provider", version: "v1"}], code: $code}' > action.json
auth0 api post actions/actions --data @action.json
auth0 api post "actions/actions/<action-id>/deploy"

# トリガーに紐付け、メールの送信を Action に向ける
auth0 api patch actions/triggers/custom-email-provider/bindings \
  --data '{"bindings":[{"ref":{"type":"action_id","value":"<action-id>"},"display_name":"email-probe"}]}'
auth0 api post emails/provider --data '{"name":"custom","enabled":true,"default_from_address":"noreply@<your-domain>","credentials":{}}'

# メールを送る操作（ログインのコードの画面でメールアドレスを入れるなど）をしてから、ログを読む
auth0 api get 'logs?per_page=3&sort=date:-1&q=type%3Afn' | jq '.[0].details'

# 元に戻す
auth0 api delete emails/provider --force
auth0 api patch actions/triggers/custom-email-provider/bindings --data '{"bindings":[]}'
auth0 api delete "actions/actions/<action-id>?force=true" --force
```

ハマったところ:

- 宛先を `example.com` にすると、Action が呼ばれる前に `the domain is blacklisted` で失敗した。Action で必ず捨てるので、自分の送信ドメインのアドレスなど、受け付けられる宛先にする
- デプロイの直後に送ると、`Actions did not run as expected.` で失敗した。`deployed_version.status` が `built` になってから送る
- `drop` の `reason` は、ログの種類 `fn`（メールの送信の失敗）の `details.error` に入る
