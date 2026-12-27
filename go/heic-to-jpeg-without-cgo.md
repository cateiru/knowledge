# Go で、cgo を使わずに HEIC を JPEG に変換する（色・向き・壊れたファイルへの備え）

iPhone の写真（HEIC）を Web アプリで受け付け、どのブラウザでも見られる JPEG にして保存するために作ったときの記録。2026年12月に、Go 1.27.5、`github.com/gen2brain/h265` 0.3.4 で確かめた。ライブラリの選び方と速さの比較は [Go で、cgo を使わずに写真のサムネイルを作る](image-thumbnail-without-cgo.md) に書いた。

## 変換する

```go
img, info, err := heic.DecodeColor(r, heic.Options{AutoRotate: true, FrameSizeLimit: 50_000_000, Threads: 1})
```

- **`Threads: 1` を付ける。** 既定では、タイルを別のゴルーチンでデコードする。ほかのゴルーチンの中の panic は `recover` できず、壊れたファイル 1 つでサーバーごと落ちるおそれがある（ソースを読んで判断したもので、実際に落ちるファイルは見つけていない）。CPU が 1 つに満たないコンテナでは、並列にしても速くならない
- **`AutoRotate: true` を付ける。** HEIC は、向きをファイルの構造（`irot`・`imir`）に持つ。iPhone の写真は EXIF にも同じ向きを書くが、規格では構造のほうだけを使う。両方を使うと回しすぎる
- `DecodeConfig` が返す寸法は、向きを直す前のもの。90 度回る写真では、`Decode` の結果と縦横が入れ替わる
- 1 色 10 ビットの HEIC は `*image.NRGBA64` で返り、1 画素に 8 バイトを使う。向きを直すときにもう 1 枚分を使うため、画素数の上限を半分にした

`image/jpeg` は `*image.RGBA` と `*image.YCbCr` に速い経路を持つが、`*image.NRGBA` にはない。透明な部分がなければ中身は同じなので、写さずに読み替える。

```go
if m, ok := img.(*image.NRGBA); ok && m.Opaque() {
	img = &image.RGBA{Pix: m.Pix, Stride: m.Stride, Rect: m.Rect}
}
```

## ICC プロファイルを引き継ぐ

iPhone の写真の色は Display P3 で、ICC プロファイルに書かれている。標準の `image/jpeg` は ICC プロファイルを書けず、そのまま保存すると sRGB とみなされて色が薄くなる。`info.ICCP` を、JPEG の先頭（SOI の 2 バイト）の直後に、APP2 の区画として差し込む。

- 区画の中身は、`ICC_PROFILE\0`、番号（1 から）、区画の数、プロファイルの順
- 1 つの区画に入るのは 65,519 バイトまで。超えたら分ける（255 個まで）

EXIF や XMP は、画素だけを書き出すため自然に残らない。撮影した場所を消す処理は要らない。

## 期限と読む量の上限を付ける

デコーダーは `context` を受け取らない。ただし、渡したものが `io.ReaderAt` と `io.Seeker` を持つと、タイルを 1 枚デコードするたびに `ReadAt` で必要な部分だけを読む。そこで、`ReadAt` の中で期限を確かめる。

```go
func (r *contextReader) ReadAt(p []byte, off int64) (int, error) {
	if err := r.ctx.Err(); err != nil {
		return 0, err
	}
	if r.remaining -= int64(len(p)); r.remaining < 0 {
		return 0, errInvalidImage
	}
	return r.Reader.ReadAt(p, off)
}
```

- `io.Reader` だけを渡すと、先にすべて読み終えるため、期限を過ぎてもデコードが止まらない
- 小さいファイルでも、同じ部分を何度も指すと際限なく読ませることができる。読む量をファイルの大きさの 4 倍までにした

## 速さとメモリ

1/4 CPU・1 GiB の `docker run` で測った、大きさを変えない JPEG（品質 90）への変換。

| 画像 | 時間 | メモリの最大 |
| --- | --- | --- |
| 約 170 万画素の写真（330 KB） | 約 0.8 秒 | |
| 4,800 万画素の写真（8.3 MB） | 約 19 秒 | 約 340 MB |

向きを直すと、4,800 万画素で約 2 秒余計にかかった。

## テスト用の HEIC を作る

`heic.Encode` で、タイルに分けたもの（`Tile`）、10 ビット（`BitDepth`）、EXIF・XMP・ICC プロファイルを付けたものを作れる。向き（`irot`）だけは付けられないため、読むときに使われない `pixi` の箱の名前を `irot` に書き換え、続く 1 バイトに反時計回りの回数を入れた。

libheif で読んだ画素と比べると、差は平均で 2〜3（255 段階。JPEG の圧縮による差を含む）で、色の偏りはなかった。

## ブラウザとサーバーの側で気を付けること

- HEIC を表示できるブラウザは限られる。Chromium では、選んだファイルのプレビューも、canvas での切り抜きもできない。`<img>` の `error` で見分け、サーバーで変換した画像に切り替えた
- `File.type` が空になることがある。拡張子（`.heic`・`.heif`）でも見分け、`accept` にも `image/*` と一緒に書く
- 先頭の `ftyp` のブランドが `mif1`（種類を問わない入れ物）のこともある。互換ブランドに `heic` か `heix` があるかも見る。AVIF も同じ入れ物を使うため、`mif1` だけでは決められない
- HEIC の中身（HEVC）には特許がある。`gen2brain/h265` は MIT ライセンスだが、README に、特許の許諾は含まれないと書かれている
