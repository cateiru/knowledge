# Playwright でスクリーンショットの画素の値を読む

角丸の継ぎ目や 1px の線など、目で見て判断しにくい細かい描画を確かめるために、スクリーンショットの一部の画素の値を数字で出す方法。画像を扱うツール（ImageMagick・Pillow など）が入っていなくても、Playwright とブラウザーの canvas だけでできる。

以下は 2026年12月に Playwright 1.65 で確かめた内容。

## 画素の値を出すスクリプト

`page.screenshot()` の `clip` で調べたい範囲だけを撮り、別のページの canvas に描いて `getImageData` で読む。`deviceScaleFactor` を変えると、端数の倍率（1.25・1.5・1.75 など）での描画も確かめられる。

```js
import { chromium } from "/path/to/node_modules/@playwright/test/index.mjs";

const [, , url, dpr, x, y, w, h] = process.argv;
const browser = await chromium.launch();
const page = await browser.newPage({
  viewport: { width: 420, height: 560 },
  deviceScaleFactor: Number(dpr),
});
await page.goto(url);
const buf = await page.screenshot({
  clip: { x: +x, y: +y, width: +w, height: +h },
});

// 別のページの canvas に描いて、赤の成分を 16 進数で並べる
const viewer = await browser.newPage();
const rows = await viewer.evaluate(async (b64) => {
  const img = new Image();
  img.src = `data:image/png;base64,${b64}`;
  await img.decode();
  const canvas = document.createElement("canvas");
  canvas.width = img.width;
  canvas.height = img.height;
  const ctx = canvas.getContext("2d");
  ctx.drawImage(img, 0, 0);
  const data = ctx.getImageData(0, 0, canvas.width, canvas.height).data;
  const out = [];
  for (let j = 0; j < canvas.height; j++) {
    const row = [];
    for (let i = 0; i < canvas.width; i++) {
      row.push(data[(j * canvas.width + i) * 4].toString(16).padStart(2, "0"));
    }
    out.push(row.join(" "));
  }
  return out;
}, buf.toString("base64"));
console.log(rows.map((r, i) => `${String(i).padStart(2)}: ${r}`).join("\n"));
await browser.close();
```

```sh
node read-pixels.mjs file:///path/to/page.html 1.5 44 50 10 8
```

- `clip` の座標は CSS ピクセルで指定し、出てくる画像は `deviceScaleFactor` 倍の大きさになる。1.5 倍で 10 × 8 の範囲を撮ると 15 × 12 の画素が並ぶ。
- 背景が一色の場所に、周りと違う値（例：背景が `24` のところに `2e` が並ぶ行）があれば、余計な線が描かれている。グラデーションで塗った面には、ディザリングで `24` と `25` のように 1 だけ違う値が混ざることがあるが、これは目には見えない。
- ESM で `import` するときは、`@playwright/test` の `index.mjs` をフルパスで指定した（pnpm のモノレポでは、ルートの `node_modules` に `playwright` そのものが置かれていないことがある）。

## 拡大して目で見る

数字ではなく拡大した画像で見たいときは、撮った画像を `image-rendering: pixelated` の `<img>` で大きく表示したページを、もう一度撮る。

```js
const p2 = await browser.newPage({
  viewport: {
    width: Math.round(w * dpr * scale),
    height: Math.round(h * dpr * scale),
  },
});
await p2.setContent(
  `<body style="margin:0"><img src="data:image/png;base64,${buf.toString("base64")}" style="image-rendering:pixelated;width:100%"></body>`,
);
await p2.screenshot({ path: "zoom.png" });
```

`viewport` の幅・高さは整数でないとエラーになる（端数の倍率では `Math.round` が要る）。

## 原因を切り分ける

余計な線が見つかったら、要素の装飾を 1 つずつ外して同じ範囲の画素を比べると、どの要素が描いているかがわかる。確かめたときは、HTML の複製の `</head>` の前に次のような `<style>` を差し込んだ（`page.addStyleTag()` でも同じことができるはずだが、試していない）。

```css
.legend {
  border-color: transparent !important;
}
```

## ほかのブラウザーで確かめる

`chromium` の代わりに `firefox`・`webkit` を import すれば同じスクリプトが動く。ブラウザーは `playwright install firefox` などで入れる。

Arch Linux では、Firefox は Ubuntu 向けのビルドが代わりにダウンロードされ（`BEWARE: your OS is not officially supported by Playwright` と出る）、そのまま動いた。WebKit は起動時に「Host system is missing dependencies」で失敗し、`libicu74` などを入れるよう求められた。Arch の ICU は新しい版なので、そのままでは入れられない。WebKit で確かめるときは、Ubuntu のコンテナの中で動かすなどの方法が要る（試していない）。
