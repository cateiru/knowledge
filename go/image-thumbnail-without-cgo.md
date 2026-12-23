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
