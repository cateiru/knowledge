# Server Action に 429 などのエラーを返したとき、クライアントに届くメッセージ

middleware やリバースプロキシ（レート制限など）が、Server Action の POST に RSC ではない応答を返したとき、クライアントの `useActionState` や `await action()` はエラーを投げる。そのメッセージは、応答の `Content-Type` で変わる。

2026年11月に Next.js 16.4.5 のクライアントのコード（`dist/client/components/router-reducer/reducers/server-action-reducer.js`）を読んで確かめた。実際に動かしてはいない。

## 動き

応答が RSC（`text/x-component`）でも、外部へのリダイレクトでもないとき、次のメッセージで `Error` を投げる。

- ステータスが 400 以上で、`Content-Type` がちょうど `text/plain` のとき: 応答の本文
- それ以外: `An unexpected response was received from the server.`

`text/plain; charset=utf-8` のように `charset` が付くと一致しないため、本文は使われない。

```js
const message =
  res.status >= 400 && contentType === "text/plain"
    ? await res.text()
    : "An unexpected response was received from the server.";
```

## 使い方

Server Action への 429 で利用者向けの文言を出したいときは、`Content-Type` を `text/plain` ちょうどにして返す。本文は `res.text()` で読まれ、UTF-8 として解釈されるので、日本語でもよい。

```ts
return new Response("短い時間に操作が集中しています。少し待ってから、もう一度お試しください", {
  status: 429,
  headers: { "Content-Type": "text/plain", "Retry-After": "60" },
});
```

ただし、投げられたエラーは error boundary（`error.tsx`）に行くため、フォームの中にメッセージを出したい場合には向かない。そのときは、Server Action の中で制限を確かめ、`{ formError: "..." }` のような戻り値で返すほうがよい。今回は、この方法を使った。
