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

### Node.js の依存もないときは、Python の標準ライブラリで読む

2026年12月には、`pngjs` を手早く使えない場所で作業したため、Python の標準ライブラリ（`zlib`・`struct`）だけで PNG を読み、赤い画素の範囲を求めた。reg-suit の差分画像（8 ビット・RGBA、インターレースなし）で動いた。ほかの形式（パレット・16 ビット・インターレース）には対応していない。

```python
import struct, zlib

def read_png(path):
    data = open(path, "rb").read()
    pos, idat = 8, b""
    while pos < len(data):
        length = struct.unpack(">I", data[pos:pos + 4])[0]
        kind = data[pos + 4:pos + 8]
        chunk = data[pos + 8:pos + 8 + length]
        if kind == b"IHDR":
            w, h, _, color_type = struct.unpack(">IIBB", chunk[:10])
        elif kind == b"IDAT":
            idat += chunk
        pos += 12 + length
    raw = zlib.decompress(idat)
    bpp = 4 if color_type == 6 else 3
    stride = w * bpp
    rows, prev, i = [], bytearray(stride), 0
    for _ in range(h):
        f = raw[i]
        cur = bytearray(raw[i + 1:i + 1 + stride])
        i += 1 + stride
        for x in range(stride):
            a = cur[x - bpp] if x >= bpp else 0
            b = prev[x]
            c = prev[x - bpp] if x >= bpp else 0
            if f == 1:
                cur[x] = (cur[x] + a) & 255
            elif f == 2:
                cur[x] = (cur[x] + b) & 255
            elif f == 3:
                cur[x] = (cur[x] + ((a + b) >> 1)) & 255
            elif f == 4:
                p = a + b - c
                pa, pb, pc = abs(p - a), abs(p - b), abs(p - c)
                cur[x] = (cur[x] + (a if pa <= pb and pa <= pc else b if pb <= pc else c)) & 255
        rows.append(cur)
        prev = cur
    return w, bpp, rows

w, bpp, rows = read_png("diff.png")
red = [
    (y, x // bpp)
    for y, r in enumerate(rows)
    for x in range(0, w * bpp, bpp)
    if r[x] > 200 and r[x + 1] < 60 and r[x + 2] < 60
]
print("y", min(p[0] for p in red), max(p[0] for p in red),
      "x", min(p[1] for p in red), max(p[1] for p in red))
```

- フィルター（行ごとの差分の符号化）を戻す処理を Python のループで書いているため遅い。1280×7600 画素の画像で数十秒かかった。
- 範囲が分かったら、`actual/` の画像の同じ場所をブラウザーなどで切り出して見る。

## アプリのバージョンを表示している画面の差分

フッターなどにアプリのバージョンを表示している画面は、バージョンを上げた PR では、その文字だけが差分になる。差分画像で赤いのがバージョンの文字だけなら、意図どおりと判断してよい。

## PR と関係のない差分は、ベースのコミットの結果と見比べる

2026年12月に、ヘルプの文言とメールのテンプレートだけを変えた PR で、アプリの VRT が 2 件の差分で失敗した。1 件はヘルプの文言を変えた意図どおりの差分だったが、もう 1 件（記録の一覧の画面）は、その PR で触っていない画面だった。

差分の画像を見比べると、次のようになっていた。

- `actual/`（PR で撮った画像）には、テストが固定の値に置き換えている経過日数（[撮るたびに変わる値を、固定の値に置き換えてからスクリーンショットを撮る](../playwright/replace-dynamic-values-before-screenshot.md)）が、置き換えたとおりに写っていた。
- `expected/`（比較元）には、置き換える前の値が写っていて、画面全体がスクロールバーの幅ほど横にずれていた。比較元の撮影のほうが揺れていたとみられる（推測）。

そこで、PR の分岐元（ベースのブランチのコミット）で動いた VRT の結果を確かめた。reg-suit の結果はコミットの SHA ごとに公開先に置かれるので、`out.json` を読めば、どの画面で差分が出たかが分かる。

```sh
# ベースのコミットの VRT の結果
curl -sS --compressed "https://<公開先>/<pathPrefix>/<ベースのコミットの SHA>/out.json" \
  | jq '{failed: .failedItems, new: (.newItems | length), passed: (.passedItems | length)}'

# ベースのコミットのチェックの結果
gh api "repos/<owner>/<repo>/commits/<ベースのコミットの SHA>/check-runs?per_page=100" \
  --jq '.check_runs[] | select(.name == "<VRT のジョブ名>") | {conclusion, html_url}'
```

ベースのコミットの VRT も、同じ 2 件の差分で失敗していた。これで、PR の変更が原因ではないと判断し、コードは直さずに、調べた結果を PR に書いた。

- 意図した差分が 1 件でもあると、ジョブを再実行しても成功しない。揺れだけで落ちたときと違い、再実行はしなかった。
- 差分の範囲は、Pillow が使える環境では `ImageChops.difference(actual, expected).getbbox()` で求められる。範囲の上下に余白を足して、`expected` と `actual` を縦に並べた 1 枚にすると、文言の変化を見比べやすい。
