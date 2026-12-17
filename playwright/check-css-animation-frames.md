# Playwright で CSS アニメーションをコマごとに確かめる

数百ミリ秒で終わるアニメーションは、`waitForTimeout` で時間を合わせて撮っても、狙ったコマにならない。ページの中で Web Animations API を使って一時停止し、時刻を指定して撮ると、毎回同じコマになる。2026年12月に Chromium で確かめた。View Transition の場合は [Playwright で View Transition のアニメーションを確かめる](check-view-transition-animations.md) を参照。

## 時刻を指定して撮る

```js
await button.click();
await page.evaluate(() => {
  for (const a of document.getAnimations()) {
    if (a.animationName) a.pause();
  }
});

for (const t of [0, 60, 120, 200, 320, 500, 800, 1100, 1600]) {
  await page.evaluate((t) => {
    for (const a of document.getAnimations()) {
      if (a.animationName) a.currentTime = t;
    }
  }, t);
  await page.screenshot({ path: `frame-${String(t).padStart(4, "0")}.png` });
}
```

- `animationName` があるのは CSS のアニメーションだけなので、トランジションを除ける。
- `currentTime` には `animation-delay` の分も含まれる。遅らせた要素も、同じ時刻を入れれば実際と同じずれ方で並ぶ。
- `page.screenshot({ animations: "disabled" })` は、終わりのあるアニメーションを最後まで進めてから撮る。見た目の回帰テストで使うもので、途中のコマを見たいときは付けない。

動きを減らす設定は、`page.emulateMedia({ reducedMotion: "reduce" })` にしてから操作し、`document.getAnimations()` に CSS のアニメーションが残っていないことで確かめられる。

## 実際の速さを GIF にする

人に見せるときは、`browser.newContext({ recordVideo: { dir, size } })` で録画し、`context.close()` のあとに ffmpeg で変換する。`-sseof` で終わりから必要な秒数だけを切り出すと、ログインなどの前置きを省ける。

```sh
ffmpeg -sseof -7.6 -i /path/to/video.webm \
  -vf "fps=25,split[a][b];[a]palettegen[p];[b][p]paletteuse" out.gif
```

## ページ全体を撮ると、横スクロールの位置が変わることがある

`fullPage: true` で撮ると、横にスクロールしておいた並びの `scrollLeft` が変わり（6301 から 1344 になった）、選んだボタンが写らなかった。表示領域だけを撮ったときは変わらなかった。画面の不具合と取り違えないよう、撮る前と後で `scrollLeft` を測って切り分ける。
