# 回線の制限（CDP）は、Service Worker を通る通信には効かない

2026年12月に、Playwright と Chrome で、本番のページの表示時間を「Slow 4G」で測ったときに確かめた。

## 起きたこと

ページの CDP セッションで `Network.emulateNetworkConditions`（待ち時間 562.5ms）を設定したのに、再読み込みの応答の開始（TTFB）が
134ms だった。ページの読み込みを Service Worker が `event.respondWith(fetch(request))` で受け持っていて、その `fetch` には制限が
かかっていなかった。

`respondWith` を呼ばない通信（POST など）には、制限が効いていた。

## 対処と注意

コンテキストを `serviceWorkers: "block"` で作ると、すべての通信に制限が効く。

ただし、Service Worker が JS・CSS をキャッシュから返すサイトでは、止めると別のずれが出る。静的ファイルが `max-age=0, must-revalidate` で
配信されていると、毎回確認の往復（304）が増え、普段より遅く測れてしまう。

- 前後を比べるときは、同じ条件どうしで比べる。止めた場合と動かした場合の両方を測っておくとよい
- 計測が期待どおりかは、TTFB が設定した待ち時間より長いかで確かめる

## 画面を隠すと値がずれる

`requestAnimationFrame` で表示された時刻を測るため、ほかのウィンドウに隠れて描画が止まらないよう、画面なしの Chrome で測った。
