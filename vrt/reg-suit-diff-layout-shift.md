# reg-suit の差分画像で、要素の高さが変わっただけかを見分ける

2026年11月に、ページの途中の 1 要素（値を表示する枠）を作り直したところ、VRT（reg-suit）でそのページ全体に差分が出た。差分画像を見て、意図した変更だけかを判断した。

## 見方

reg-suit のレポートには、ページごとに `actual/`・`expected/`・`diff/` の画像が置かれる。`diff/` の画像は、変わった画素が赤く塗られる。

- 変えた要素より上が無変化（薄く表示されるだけ）で、その要素から下がほぼ全部赤い場合は、要素の高さが変わって下の内容が縦にずれただけのことが多い。
- このとき、赤い部分の文字が二重に重なって見える（変更前と変更後の位置の両方が塗られる）のが目印になる。
- ずれただけかどうかは、`actual/` の画像で下の内容がそのまま並んでいることを確かめて判断する。

## アニメーションの途中で撮られた揺れ

2026年11月に、表示を変えていない（依存のバージョンの書き方だけを変えた）変更でも差分が出た。次の点から、変更とは関係のない揺れと判断した。

- 差分の赤い部分が、ポップオーバーの角の 1〜2 画素だけや、カーソルを合わせた行の背景色の有無だけだった。開くアニメーションやホバーのトランジションの途中で撮られたとみられる（推測）。
- 失敗したジョブだけを再実行すると、差分の出る画面の顔ぶれが入れ替わった（1 回目は 2 件、2 回目は別の 1 件を含む 3 件）。

差分のあった画面の一覧は、レポートの `out.json` の `failedItems` で読める。

## 注意

- 高さが変わると、それより下の変化はずれに埋もれて差分画像では見分けられない。下の部分にも意図しない変化がないかは、`actual/` と `expected/` を見比べて確かめる。
- レポートの画像を curl で取るときは `--compressed` が要ることがある（[curl で取った画像が gzip のまま保存される](../web/curl-gzip-content-encoding.md)）。

## 縦に長い差分画像で、変わった場所を切り出して見る

2026年11月に、アイコンを一覧にした縦に長いページ（幅 1280 画素・高さ 8000 画素ほど）で差分が出た。全体を縮小して見ると、小さなアイコンの線の差分は見分けられない。そこで、赤い画素の範囲を求めてから、変更前・変更後・差分の同じ場所を切り出して並べた。

画像を扱う Python のライブラリ（Pillow）や ImageMagick が入っていない環境だったため、Node.js の `pngjs` と `sharp` を使った（プロジェクトの依存に入っていたもの）。

```js
const { PNG } = require("pngjs");
const sharp = require("sharp");
const fs = require("fs");

// 差分画像の赤い画素の範囲を求める
const p = PNG.sync.read(fs.readFileSync("diff.png"));
let y0 = Infinity, y1 = -1;
const bands = new Set();
for (let y = 0; y < p.height; y++) {
  for (let x = 0; x < p.width; x++) {
    const i = (y * p.width + x) * 4;
    if (p.data[i] > 200 && p.data[i + 1] < 60 && p.data[i + 2] < 60) {
      y0 = Math.min(y0, y);
      y1 = Math.max(y1, y);
      bands.add(Math.floor(y / 50) * 50);
    }
  }
}
console.log(y0, y1, [...bands].sort((a, b) => a - b));

// 同じ場所を 3 枚から切り出し、縦に並べた 1 枚にする
(async () => {
  const area = { left: 560, top: 180, width: 360, height: 180 };
  const parts = [];
  for (const name of ["expected.png", "actual.png", "diff.png"]) {
    parts.push(await sharp(name).extract(area).png().toBuffer());
  }
  await sharp({ create: { width: 360, height: 560, channels: 3, background: "#888" } })
    .composite(parts.map((input, i) => ({ input, left: 0, top: i * 190 })))
    .png()
    .toFile("compare.png");
})();
```

- 赤い画素の行を 50 画素ごとにまとめて出すと、同じ差分が繰り返し出ている（同じアイコンを色違いで並べた区画ごとに出る）のか、1 か所だけなのかが分かる。
- 繰り返しなら、そのうち 1 区画を切り出して見れば足りる。

## アプリのバージョンを表示している画面の差分

フッターなどにアプリのバージョンを表示している画面は、バージョンを上げた PR では、その文字だけが差分になる。差分画像で赤いのがバージョンの文字だけなら、意図どおりと判断してよい。
