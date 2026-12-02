# OAuth の同意画面で、クライアント名のなりすましを見分けられるよう redirect_uri を見せる

MCP の OAuth では、クライアントが動的クライアント登録（DCR）で名乗った名前（`client_name`）は自己申告で、だれでも有名なアプリの名前を名乗れる。同意画面に名前だけを出していると、ユーザーは偽物を見分けられない。2026年12月に、同意画面に「許可したあとの移動先」として redirect_uri のホストと URI 全体を出すようにしたときに確かめたことをまとめる。

## 何を見せるか

- 名前ではなく、認可コードの渡し先（redirect_uri）がクライアントの本当の正体に近い。登録済みの redirect_uri と照らし合わせたものだけが来るので、偽物のクライアントは自分のホストを redirect_uri にするしかない。
- ひと目で確かめるホストを太字で大きく出し、その下に URI 全体を小さく添えると読みやすい。
- 見出しは「接続先」だと、何の接続先か分かりにくい。「許可したあとの移動先」のように、ユーザーから見た意味で書く。

## ホストは `new URL()` で取り出し、URI 全体は `href` で出す

文字列のまま出したり、自前で `://` のあとを切り出したりすると、次のような偽装にだまされる。Node.js 26 で確かめた。

```js
new URL("https://chatgpt.com@attacker.example/callback").host;
// => "attacker.example"（"chatgpt.com" はユーザー名の部分）

new URL("https://chаtgpt.com/callback").href;
// => "https://xn--chtgpt-4nf.com/callback"（キリル文字の а を含むホストは Punycode になる）
```

- `host` はユーザー名の部分（`@` の前）を含まないので、実際の送り先のホストを太字で出せる。ポートも含む（`localhost:6274` など）。
- `href` はホストを小文字にし、Punycode に変えた形を返す。受け取った文字列をそのまま出すと、見た目の似た文字で別のホストを装える。
- http(s) 以外（`cursor://...` のようなアプリのスキーム）はホストに意味がないので、URI 全体をそのまま出す。`new URL()` が例外を投げる値も、そのまま出す。

```ts
export function describeRedirectUri(redirectUri: string) {
  let url: URL;
  try {
    url = new URL(redirectUri);
  } catch {
    return { host: redirectUri, uri: null };
  }
  if (url.protocol !== "https:" && url.protocol !== "http:") {
    return { host: redirectUri, uri: null };
  }
  return { host: url.host, uri: url.href };
}
```

## DCR と CIMD で表示を分けなくてよい

`@cloudflare/workers-oauth-provider` の `parseAuthRequest()` は、DCR で登録したクライアントでも、CIMD（`client_id` がメタデータの URL）のクライアントでも、`lookupClient()` で得たクライアントの `redirectUris` と、リクエストの `redirect_uri` を照らし合わせる（ライブラリの `dist` のコードで確かめた）。照合を通った `authRequest.redirectUri` を同意画面に渡せば、どちらのクライアントも同じ経路で検証済みの値になる。

- CIMD の `client_id` の URL のホストも正体を表すが、DCR のクライアントには無い。両方に同じ表示を出したいなら、redirect_uri だけを見せればよい。
- 同意画面のページが Worker とは別（Next.js など）の場合、検証済みの値をヘッダーなどで渡すことになる。外から同じヘッダーを付けて偽の内容を出させないよう、Worker で受け取ったリクエストから先にそのヘッダーを取り除く。

## 説明文を足すならどこに

「名前はアプリ自身が名乗ったものです」のような注記は、同意画面を読みにくくする。同意画面の説明を減らしたい場合は、ヘルプの手順の中で「移動先が、接続を始めたアプリのもの（例: ChatGPT なら chatgpt.com）か確かめる」と案内する方法もある。
