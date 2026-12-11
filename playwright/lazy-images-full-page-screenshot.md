# ページ全体のスクリーンショットに、遅延読み込みの画像を写す

`<img loading="lazy">` のあるページを、Playwright の `page.screenshot({ fullPage: true })` で撮ると、表示領域の外の画像が読み込まれないまま写ることがある。
ページ全体を撮るときも、Playwright はページをスクロールしないため、ブラウザが「画面に近づいた」と判断せず、遅延読み込みの画像を読み込まない。

2026年12月に、Playwright 1.65（Chromium）で、静的なページの VRT を作ったときに対処した。

## 対処

撮る前に、すべての画像の `loading` を `eager` に変えて読み込ませ、`decode()` で描画できる状態になるまで待つ。
読み込めなかった画像があれば、壊れた画像を撮る前にテストを失敗させる。

```ts
import { expect, type Page } from "@playwright/test";

async function loadAllImages(page: Page) {
  await page.evaluate(async () => {
    const images = [...document.images];
    for (const image of images) {
      image.loading = "eager";
    }
    await Promise.all(images.map((image) => image.decode()));
    await document.fonts.ready;
  });
  expect(
    await page.evaluate(() =>
      [...document.images]
        .filter((image) => !image.complete || image.naturalWidth === 0)
        .map((image) => image.src),
    ),
  ).toEqual([]);
}
```

- `decode()` は、画像の読み込みに失敗すると reject するので、そのままテストが失敗する。
- `loading` を書き換えても見た目は変わらないので、スクリーンショットには影響しない。

この関数を呼んでから撮ると、表示領域の外の画像もすべて写った。同じページを 2 回撮って、PNG のハッシュが一致することも確かめた。

## ほかの方法

ページを少しずつスクロールしてから撮る方法もあるが、スクロールの位置や待つ時間で結果が揺れやすく、スクロールに反応する要素があると見た目も変わる。
`loading` を書き換える方法は、ページの状態を変えずに済むのでこちらにした。
