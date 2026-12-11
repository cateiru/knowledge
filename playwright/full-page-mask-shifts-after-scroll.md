# ページ全体のスクリーンショットで、mask がスクロールした分だけずれる

2026年12月に、Playwright 1.65（Chromium）の VRT で確かめた。

## 起きたこと

画面の下にあるボタンを押してから、`page.screenshot({ fullPage: true, mask: [...] })` でページ全体を撮った。ボタンを押すと、Playwright がボタンを表示領域に入れるためにページをスクロールする。

その結果、mask の塗りがスクロールした分だけ上にずれ、隠したかった要素（フッターのバージョンの表記）がそのまま写った。バージョンを上げるたびに、そのページだけ VRT に差分が出ていた。

撮る直前の値は次のとおりだった。

- `window.scrollY` は 255
- 隠したい要素の `getBoundingClientRect().top` は 1006.9

塗りは 1007px の位置から描かれ、スクロールの分が足されていなかった。正しい位置は 1262px。

## ずれるかどうかは、ページの高さによって変わる

同じ撮り方で、ページの高さとスクロールの位置を変えて試した（表示領域は 1280×720）。

| ページの高さ | スクロールの位置 | 結果 |
| --- | --- | --- |
| 975px | 200 | ずれない |
| 1311px | 255 | ずれる |
| 1343px | 255・400 | ずれる |
| 1937px | 約 1043 | ずれない |
| 2874px | 200・1043 | ずれない |
| 8897px | 1043 | ずれない |

Chromium がどの条件でずれるのかは、特定できていない。

Playwright の mask は、top layer（`popover`）に置いた画面に固定の要素の中に、表示領域からの座標（`getBoundingClientRect()`）で塗りを描く。ページ全体を撮るとき（`captureBeyondViewport`）の、固定の要素の描かれ方の違いでずれるとみている（推測）。

## 対処

ずれるテストで、撮る前に先頭までスクロールを戻す。

```ts
await page.evaluate(() =>
  window.scrollTo({ top: 0, left: 0, behavior: "instant" }),
);
```

撮影の共通の関数で、毎回先頭へ戻すのはやめた。画面の下の行に `hover()` してから撮るテストで、スクロールによってマウスの下の要素が変わり、ホバーが外れて差分が出たため。先頭へ戻すのは、撮る前にマウスを動かすなど、ホバーに影響しないテストだけにする。

## ずれた画像を探す

mask の色（既定は `#FF00FF`）の行の範囲を、画像ごとに求めた。そのページでは隠す要素（フッター）がページの最後にある。そこで、ページ全体の画像で、一番下の塗りが画像の下端に接していないものを探した。

[pngjs](https://www.npmjs.com/package/pngjs) で、横幅の 90% 以上が mask の色の行のまとまりを出す。

```js
// node bands.cjs <画像のディレクトリ>
const fs = require("node:fs");
const path = require("node:path");
const { PNG } = require("pngjs");

const dir = process.argv[2];
for (const name of fs.readdirSync(dir).sort()) {
  const { width, height, data } = PNG.sync.read(
    fs.readFileSync(path.join(dir, name)),
  );
  const bands = [];
  let start = -1;
  for (let y = 0; y < height; y++) {
    let count = 0;
    for (let x = 0; x < width; x++) {
      const i = (y * width + x) * 4;
      if (data[i] === 255 && data[i + 1] === 0 && data[i + 2] === 255) count++;
    }
    const full = count >= width * 0.9;
    if (full && start < 0) start = y;
    if (!full && start >= 0) {
      bands.push([start, y]);
      start = -1;
    }
  }
  if (start >= 0) bands.push([start, height]);
  const ok = bands.at(-1)?.[1] === height;
  console.log(`${ok ? "OK" : "NG"} ${width}x${height} ${JSON.stringify(bands)} ${name}`);
}
```

`NG` のうち、表示領域だけを撮った画像（ダイアログなど）は、隠す要素が画面の外にあって塗りがないだけのことが多い。高さが表示領域より大きく、塗りがページの途中にある画像が、ずれたものになる。236 枚のうち、ずれていたのは 1 枚だった。

## 直すときの注意

reg-suit の `reg-keygen-git-hash-plugin` は、PR の変更前の画像としてマージベースの画像を使う。そのため、ずれを直した PR では、直したページに差分が出る。

ほかの PR の VRT を通すには、直す変更を別の PR にして先にマージし、ほかの PR をその上に載せ直す（rebase する）。
