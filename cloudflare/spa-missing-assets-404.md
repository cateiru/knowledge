# Workers の静的アセットで SPA を配信するとき、ない JS に HTML を返さない

2026年12月に、React Router の SPA を `wrangler dev`（4.175.0）で配信して確かめた。本番の CDN ではまだ確かめていない。

## 起きること

`not_found_handling = "single-page-application"` は、ファイルがないすべてのパスに `index.html` を 200 で返す。画面のパスだけでなく、デプロイでなくなった古い JS のパスも対象になる。

しかも `_headers` で `/assets/*` に `immutable` を付けていると、その HTML にも付く。JS の URL に対する HTML が、ブラウザに長く残ることになる。

## 対処

`404-page` にして、画面のパスだけを `_redirects` で SPA の HTML に書き換える。

```toml
[assets]
directory = "build/client"
not_found_handling = "404-page"
html_handling = "drop-trailing-slash"
run_worker_first = ["/api/*"]
```

```text
/items / 200
/items/* / 200
```

これで、画面のパスは 200、ない JS と知らない URL は 404 になった。

## 404 を Worker で作る

`404-page` では、ない JS への 404 にも `_headers` の `immutable` が付く。新しい版に切り替わる途中で、まだ配られていない JS を読んだブラウザが、「見つからなかった」ことを 1 年覚えるおそれがある（推測）。

`not_found_handling = "none"` にして、404 を Worker で返すと、`Cache-Control` を自分で決められる（2026年12月、`wrangler dev` 4.177.0 で確かめた）。

```ts
const response = await env.ASSETS.fetch(request);
if (response.status !== 404) return response;
return new Response("Not Found", {
  status: 404,
  headers: { "Cache-Control": "no-store" },
});
```

ブラウザがページとして開いたとき（`Accept` に `text/html` がある）は、同じ 404 で SPA の HTML を返し、中身は画面に描かせた。

## 注意

- 書き換え先は `/index.html` ではなく `/` にする。`/index.html` と書くと、`Infinite loop detected in this rule` と警告されて無視された
- `404.html` を用意する
- `html_handling` が既定のままだと、`terms/index.html` として書き出したページの `/terms` は `/terms/` へ 307 でリダイレクトされる。`drop-trailing-slash` なら `/terms` のまま返る
- `_headers` の `immutable` は 404 の応答にも付いた。前の版に戻したときに、ブラウザに残った 404 が使われるおそれがある（推測）
- Worker で処理するパスは `run_worker_first` に書く。画面のパスを足したら `_redirects` にも足す
- 開いたままの古いタブは、なくなった JS を読もうとして失敗する。ページを読み直して復旧させる処理は別に要る

## 参考

- [Single Page Application (SPA)](https://developers.cloudflare.com/workers/static-assets/routing/single-page-application/)
- [Redirects](https://developers.cloudflare.com/workers/static-assets/redirects/)
