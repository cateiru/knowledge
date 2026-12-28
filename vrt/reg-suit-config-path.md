# reg-suit の設定ファイルを、ルートではない場所に置く

`regconfig.json` をリポジトリのルート以外（`e2e/configs/` など）に置くときの、パスの扱いと確かめ方。
2026年12月に reg-suit 0.14.5 で、実装を読んだうえで実際に動かして確かめた。

## やり方

`-c`（`--config`）で設定ファイルのパスを渡す。対象ごとに設定を分けて、使い分けることもできる。

```sh
reg-suit run --config e2e/configs/regconfig.json
reg-suit run --config e2e/configs/regconfig.<target>.json
```

渡さないと、ルートの `regconfig.json` だけを探す。CI で `reg-suit run` を直接呼んでいる箇所が残っていないか確かめる。npm スクリプトにまとめておくと、直す場所が 1 か所で済む。

## パスの起点は、設定ファイルの場所ではない

次のパスは、どれも同じ場所を起点にする。

- `--config` に渡す相対パス
- 設定の中の `core.workingDir`
- 設定の中の `core.actualDir`

起点は、カレントディレクトリから上にたどって最初に見つかる `package.json` のディレクトリ。設定ファイルを移しても、中の値に `../` を付ける必要はない。サブディレクトリから実行しても同じ結果になる。

モノレポでは、`package.json` を持つサブパッケージの中で実行すると、そのサブパッケージが起点になることに注意する。

## パスを間違えると、別のエラーに見える

設定ファイルが見つからなくても、そのことはエラーにも警告にもならず、既定の設定で進む。既定の `actualDir` は `directory_contains_actual_images` なので、`reg-suit run` は次のエラーで落ちる（終了コードは 1）。

```text
Error: ENOENT: no such file or directory, stat '/path/to/repo/directory_contains_actual_images'
```

このエラーが出たら、画像の書き出し先ではなく `--config` のパスを疑う。`-v` を付けると、読み込めなかったことが表示される。

```text
Failed to load config file: /path/to/repo/e2e/configs/<typo>.json
```

## 移したあとの確かめ方

`compare` は、保存先（S3 など）との通信をしないので、手元で認証情報なしに試せる。`actualDir` に画像を 1 枚置いて、`-v` を付けて実行する。

```sh
reg-suit compare -v --config e2e/configs/regconfig.json
```

- `Failed to load config file` が出ないこと
- 表示される `actualDir` と `workingDir` の絶対パスが、移す前と同じこと

変更したファイルの一覧で VRT を実行するかを決めている CI では、判定に使うパスも直す。前のパスのまま残すと、設定を変えても VRT が動かない。
