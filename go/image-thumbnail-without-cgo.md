# Go で、cgo を使わずに写真のサムネイルを作る（JPEG・HEIC の速さとメモリ）

cgo を使わない Go のライブラリだけで、写真から長辺 512px の WebP を作り、時間とメモリを測った記録。小さなコンテナ（Cloudflare Containers など）で足りるかを見るため、`docker run` の `--cpus` と `--memory` で制限をかけた。2026年12月に、Go 1.27.5、gen2brain/webp 0.6.4、gen2brain/h265 0.3.4、gen2brain/heic 0.7.2、`golang.org/x/image` 0.49.0 で確かめた。

## 結果

縮小は `draw.CatmullRom`。画像は合成した写真風のもので、1〜2 回ずつの計測なので、目安として見る。

| 画像 | 1/16 CPU・256 MiB | 1/4 CPU・1 GiB | 1/2 CPU・4 GiB | メモリの最大 |
| --- | --- | --- | --- | --- |
| JPEG 1,200 万画素 | 約 10 秒 | 約 2.3 秒 | 約 1 秒 | 約 82 MiB |
| JPEG 4,800 万画素 | 未計測 | 約 8 秒 | 約 4 秒 | 約 196 MiB |
| HEIC 1,200 万画素（h265） | 約 26 秒 | 約 6 秒 | 約 3 秒 | 約 160 MiB |
| HEIC 4,800 万画素（h265） | 未計測 | 約 24 秒 | 約 11 秒 | 約 493 MiB |
| HEIC 1,200 万画素（heic） | メモリ不足 | 約 21 秒 | 6〜10 秒 | 約 343 MiB |
| HEIC 4,800 万画素（heic） | 未計測 | メモリ不足 | 27〜34 秒 | 約 1.6 GiB |

- JPEG は、標準の `image/jpeg` で実用になる。時間の多くは読み込みではなく、縮小と WebP への変換にかかった
- HEIC は、`github.com/gen2brain/h265/heic` を使う。Go だけで書かれていて SIMD にも対応し、`gen2brain/heic` より 2〜4 倍ほど速く、メモリも半分以下だった
- `gen2brain/heic` は、共有ライブラリの libheif がなければ、Rust 製のデコーダーを WebAssembly にしたものを wazero で動かす。小さなコンテナには重い
- どちらも `image.RegisterFormat` で登録されるため、import を差し替えるだけで切り替えられる
- cgo で libheif・libvips を使う方法は試していない

## `nodynamic` を付けないと、static なイメージで起動しない

`CGO_ENABLED=0` でビルドしても、gen2brain/webp や gen2brain/heic を使うと動的リンクの実行ファイルになる。端末に共有ライブラリがあればそちらを使うための仕組みで、distroless の static イメージに入れると、次のエラーで起動しない。

```text
exec /app: no such file or directory
```

ファイルがないように見えるが、足りないのは動的リンカー。ビルドタグで、共有ライブラリを探さないようにする。

```sh
CGO_ENABLED=0 go build -tags nodynamic -trimpath -ldflags='-s -w' -o app .
file app   # 「statically linked」と出ることを確かめる
```

この実行ファイルを入れたイメージは、h265 を使った場合で 20.1 MB だった。

## メモリの最大値を測る

コンテナの中から `/proc/self/status` の `VmHWM` を読むと、プロセスが使ったメモリの最大値が分かる。画像ごとに新しいコンテナで測らないと、前の画像の値が残る。

## WebP の写真だけ白っぽくなる

`gen2brain/webp` の `Decode` は、WebP の YCbCr（明るさ 16〜235・色 16〜240 の範囲）を、そのまま `image.YCbCr` に入れて返す。Go の `image.YCbCr` は 0〜255 の範囲を前提にするため、そのまま使うと色が薄くなる。読み込んだ後に、範囲を広げる。

```go
luma[i] = clamp(float64(i-16) * 255 / 219)       // Y
chroma[i] = clamp(float64(i-128)*255/224 + 128)  // Cb・Cr
```

## 縮小を速くする

`draw.CatmullRom` は、元の画素の数だけ時間とメモリを使う。JPEG（`image.YCbCr`）は、先に整数分の 1 に平均で縮め、仕上がりの 2 倍より大きく残してから `CatmullRom` にかけると、見た目を保ったまま速くなった（1/4 CPU・1 GiB）。

| 画像 | 前 | 後 |
| --- | --- | --- |
| JPEG 1,200 万画素 | 約 2.8 秒 | 約 1.6 秒 |
| JPEG 4,800 万画素 | 約 9.0 秒 | 約 2.9 秒 |

## 受け付ける大きさの上限を決める

- 標準の `image/jpeg` は、プログレッシブ JPEG の係数を 1 画素に 12 バイトほど持つ。色を間引かない（4:4:4）ものでは、合わせて 1 画素に約 15 バイトになる。メモリの上限を決めるのは、ふつうの写真ではなくこの形
- CMYK の JPEG は、色を直すための写しも作るため、さらに多く使う。上限を半分にした
- 画素数だけでなく、一辺の長さにも上限が要る。`CatmullRom` は辺の長さの分だけ中間のメモリを使うため、1 × 20,000,000 px のような PNG は、画素数が少なくても 1 GiB を超える
- `image/gif` や WebP の `DecodeAll` は、コマの数だけメモリを使う。1 枚目だけを読む `Decode` を使う
- 5,000 万画素を上限にすると、上限いっぱいの画像でも 1 GiB のコンテナに収まった（最大 約 870 MiB）
