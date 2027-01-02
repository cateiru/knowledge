# Web の SVG アイコンを、色を差し替えられる形で SwiftUI に持ち込む

2027年1月に、Xcode 27.3・iOS 27.3 のシミュレーターで確かめた。Web の React コンポーネントで描いた数十個の SVG アイコンを、iOS アプリでも一部の色を変えて描きたいときの方法。

## Swift に書き写さず、生成する

手で写すとパスの誤りに気づきにくく、Web の側を直したときにもずれる。Web のコンポーネントを `react-dom/server` で描き、その SVG から Swift のファイルを作る。

- 生成は Vitest のテストの中で行い、`toMatchFileSnapshot` で書き出す。`vitest run <file> --update` が書き出し、`--update` なしの実行がずれの検査になる。CI に新しいしくみを足さなくてよい
- 色は値ではなく役割（体・耳・輪郭など）で持ち、描くときに決める。SVG の class から役割を決められる
- 生成したファイルの先頭に `// swift-format-ignore-file` を書き、フォーマットの対象から外す

## パスは生成するときに単純にする

SVG のパスには相対座標・省略形（`h`・`v`・`s`）・弧（`a`）・`transform` がある。Swift でこれを読むと、読む側が複雑になる。生成するときに、絶対座標の `M`・`L`・`C`・`Z` だけに直しておくと、Swift の側は 4 つの命令を `Path` に移すだけで済む。

- 対応していない命令は、無視せずに例外にする。`s` の対応漏れに、これで気づけた
- 円・角丸の四角も、同じパスにそろえる

描いた結果は、Web をブラウザで描いた画像と Xcode のプレビューを並べて、ライト・ダークで見比べる。

## SwiftUI で気づいたこと

- `glassProminent` のボタンは、ラベルに `foregroundStyle` を付けても、ツールバーでは印が白のままだった。明るい色で塗ると見えにくい。`glassEffect(.regular.tint(...).interactive(), in: .circle)` で自前で描き、ツールバーの項目に `sharedBackgroundVisibility(.hidden)` を付けると、好きな色の印を置けた
- `extension Color` の `init` の中で `self.init` を呼ぶコードは、通常のビルドは通るのに、プレビューだけがビルドに失敗した。`static func` に変えると通った
- `#Preview("名前", arguments: 配列) { 値 in ... }` で、色のテーマなどの組み合わせを 1 つの定義で並べられる
