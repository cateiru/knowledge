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
