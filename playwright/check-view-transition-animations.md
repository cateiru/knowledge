# Playwright で View Transition のアニメーションを確かめる

View Transition（`document.startViewTransition`）で付けた動きが、狙った擬似要素に狙ったアニメーションとして走っているかを、Playwright で確かめた。2026年12月に Playwright 1.65 の Chromium で試した。

## 難しいところ

- 動きは `::view-transition-new(<name>)` などの擬似要素に付くので、要素を取ってきて調べる方法が使えない。
- 300ms ほどで終わるので、`page.screenshot()` を何回か呼んでも途中の様子を撮れるとは限らない。

## アニメーションを遅くする

Chrome DevTools Protocol（CDP）の `Animation.setPlaybackRate` で、ページのアニメーション全体を遅くできる。View Transition の擬似要素のアニメーションも遅くなった。

```js
const client = await context.newCDPSession(page);
await client.send("Animation.enable");
// 1/10 の速さにする（300ms の動きが 3 秒になる）
await client.send("Animation.setPlaybackRate", { playbackRate: 0.1 });
```

遅くなるのはアニメーションだけで、`setTimeout` などの時間は遅くならない。たとえば 5 秒で消えるトーストは、遅くしても 5 秒で消える。遅くした動きを待っているうちに時間切れにならないよう、待ち時間に気を付ける。

## 走ったアニメーションを一覧にする

`document.getAnimations()` には、View Transition の擬似要素のアニメーションも含まれる。`effect.pseudoElement` でどの擬似要素のものかがわかる。

```js
const animations = await page.evaluate(() =>
  document.getAnimations().map((a) => ({
    pseudo: a.effect?.pseudoElement,
    name: a.animationName,
    duration: a.effect?.getComputedTiming().duration,
  })),
);
console.log(JSON.stringify(animations));
```

操作の直後（50ms 後など）に読むと、次のような結果になった。

```text
::view-transition-group(root) -ua-view-transition-group-anim-root 250
::view-transition-new(_x0pokm0tsgd) app-toast-enter 300
```

- 自分で付けたキーフレーム名（`app-toast-enter`）と長さが出ていれば、CSS が当たっている。
- 既定の動きのまま（`-ua-view-transition-fade-in` など）なら、セレクターが当たっていない。
- `::view-transition-old(root)` を `display: none` にしたときは、root の古い画像のアニメーションが一覧に出ないことでも確かめられる。
- `getComputedTiming().easing` は、キーフレームごとの `animation-timing-function` ではなく効果全体の easing なので、`linear` と出る。

`reducedMotion: "reduce"` のコンテキストで同じ操作をして一覧が空なら、視差効果を減らす設定で動かしていないことも確かめられる。

```js
const context = await browser.newContext({ reducedMotion: "reduce" });
```

## 決めた時点で止める

`startViewTransition` を包み、`ready` のあとにすべてのアニメーションを `pause()` して `currentTime` を進めると、「100ms 後」「200ms 後」の様子を毎回同じ位置で撮れる。待ち時間に頼らないので、コマ送りの画像を並べて見比べるときに向いている。

```js
await page.addInitScript(() => {
  const original = Document.prototype.startViewTransition;
  Document.prototype.startViewTransition = function (...args) {
    const transition = original.apply(this, args);
    transition.ready.then(() => {
      window.__animations = document
        .getAnimations()
        .filter((a) => a.effect?.pseudoElement?.startsWith("::view-transition"));
      for (const a of window.__animations) a.pause();
    });
    return transition;
  };
});

// リンクを押したあと
await page.waitForFunction(() => window.__animations);
for (const time of [0, 50, 100, 200, 300]) {
  await page.evaluate((t) => {
    for (const a of window.__animations) a.currentTime = t;
  }, time);
  await page.screenshot({ path: `/path/to/frame-${time}.png`, animations: "allow" });
}
// 終わらせないと、次の操作ができない
await page.evaluate(() => {
  for (const a of window.__animations) a.finish();
});
```

## 途中の様子を撮る

遅くしたうえで、操作から少し待ってスクリーンショットを撮ると、途中の様子が写った。スクリーンショットには、View Transition の擬似要素で描かれた画像も写る。

```js
await page.getByRole("button", { name: "保存" }).click();
await page.waitForTimeout(600); // 1/10 の速さで、本来の 60ms 後くらい
await page.screenshot({ path: "/path/to/enter-mid.png" });
```

消える動きは、要素が DOM から外れたあとも古い画像として残る。撮ったときに `locator.count()` が 0 でも、画像には薄くなっていく途中の要素が写っていれば、消える動きが付いている。

## 動いているあいだに操作できるか

View Transition のあいだは、既定では `::view-transition` の擬似要素がクリックを受け止める。`pointer-events: none` を付けた場合に押せるかは、動いているあいだに別のボタンを `click({ timeout: 2000 })` して、タイムアウトせずに押せるかで確かめた。

## 確かめる場所

アプリ全体を立ち上げるとログインなどが必要になる部品は、Storybook の `iframe.html?id=<story id>&viewMode=story` を開くと手早く確かめられる。story の ID は、Storybook の `index.json` の `entries` のキーで調べられる。
