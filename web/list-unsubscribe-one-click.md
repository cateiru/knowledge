# メールの「配信停止」を、ログインなしのワンクリックに対応させる（List-Unsubscribe）

Next.js（App Router）を Cloudflare Workers で動かすアプリで、お知らせのメールをログインせずに止められるようにしたときのメモ（2026年12月）。メールは Cloudflare Email Service の `send_email` バインディングで送っている。

確かめたのは、単体テストと、dev サーバーに One-Click の POST を送って実際に止まるところまで。**本物のメールの DKIM の署名と、メールアプリに「配信停止」が出るところは、書いた時点ではまだ確かめていない。**

## 付けるヘッダー

```text
List-Unsubscribe: <https://example.com/unsubscribe/<トークン>/one-click>
List-Unsubscribe-Post: List-Unsubscribe=One-Click
```

- `List-Unsubscribe` だけでは、URL をブラウザで開く案内にしかならない。`List-Unsubscribe-Post` も付けると、メールアプリが画面を開かずに POST で止められる（[RFC 8058](https://www.rfc-editor.org/rfc/rfc8058.html)）。
- RFC 8058 は、両方のヘッダーが DKIM の署名に含まれることを求めている。署名がないと、メールアプリは One-Click を出さないことになっている。送ったメールの原文で、`DKIM-Signature` の `h=` を確かめる。
- Cloudflare Email Service では、どちらも許可されたヘッダーに入っている（[ヘッダーの一覧](https://developers.cloudflare.com/email-service/reference/headers/)）。`List-Unsubscribe` の URL は HTTPS だけで、値は 2,048 バイトまで。`List-Unsubscribe-Post` は上の値と完全に一致しないと断られる。

## URL を 2 つに分ける

| URL | 使うところ | 動き |
| --- | --- | --- |
| `/unsubscribe/<トークン>/one-click` | ヘッダー | POST で、すぐに止めて 200 を返す。GET は止めずに下のページへ送る |
| `/unsubscribe/<トークン>` | 本文 | 止めるかを確かめるページ。ボタンを押したときに止める |

- **GET では止めない。** メールのリンクは、安全かどうかの検査や先読みで自動的に開かれることがある。
- **POST ではリダイレクトしない。** RFC 8058 が、送信者はリダイレクトを返してはいけないとしている。Cookie も付かないので、URL だけで誰の分かが分かるようにする。
- RFC は同じ URL を GET と POST で使う前提だが、App Router では同じパスに `page.tsx` と `route.ts` を置けない。パスを分けて、`route.ts` の GET から確かめるページへ送れば、One-Click に対応していないメールアプリでも使える。
- 未ログインをログイン画面へ送る middleware があるときは、このパスを除く。忘れると、POST がログイン画面へのリダイレクトになる。ログインしていない状態で 200 が返ることを、E2E で確かめるようにした。

## トークンは、期限のない署名付きの JWT にする

ユーザーの ID を HS256 で署名した（`jose` の `SignJWT`）。DB に何も保存しなくてよい。

- 検証では、`algorithms` を `HS256` だけに固定し、`aud` に用途を入れて確かめる。同じ鍵で署名したほかの JWT を受け付けないため。
- **期限は付けなかった。** できるのはメールを止めることだけで、期限が切れて止められないと、迷惑メールとして報告されやすい。報告されたアドレスは送信停止のリストに入り、同じ送信元のログインのコードも届かなくなる。
- 代わりに、鍵を変えると、それまでに送ったメールの URL がすべて使えなくなる。定期的に変えない。
- メールを転送すると、受け取った人も止められる。止めるだけなので許容した。止めた後にもう一度受け取る操作は、ログインが必要な設定画面だけに置いた。

## 鍵がないときは、メールを送らない

鍵を設定し忘れたままデプロイすると、止められないメールが届き続ける。鍵がない・短いときは送信をやめて、エラーのログを残すようにした。この作りでは、デプロイの前に鍵を設定しておく必要がある。

開発環境では固定の鍵を使い、E2E からも同じ鍵で署名できるようにした。切り替えは `process.env.NODE_ENV === "development"` で行う。`next build` も、`wrangler deploy` のバンドルも、この値をビルド時に `production` に置き換える（wrangler は、環境変数 `NODE_ENV` を設定していればその値を使う）。

## レート制限は、IP アドレスでは数えない

One-Click の POST は、メールのサービスが多くの人の分を同じ IP アドレスから送ると考えられる（推測）。IP アドレスで数えると、止められない人が出る。署名を確かめるまで DB に触れないようにして、制限は付けなかった。

## 関連

- [Workers の定期実行から、お知らせのメールを二重に送らずに送る](../cloudflare/workers-send-email-digest.md)
