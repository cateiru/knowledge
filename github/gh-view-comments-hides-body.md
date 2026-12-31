# gh issue view --comments をパイプやスクリプトで使うと、本文が出ない

`gh issue view <番号> --comments` は、端末で実行すると本文とコメントの両方を表示する。出力をパイプやファイルに渡すと、
コメントだけになる。コメントのない issue では、何も出力されない（2026年12月、gh 2.108.0 で確かめた）。

```sh
gh issue view <番号> --comments | wc -c   # 0（コメントのない issue）
gh issue view <番号> | wc -c              # 本文の大きさ
```

エラーにはならず、終了コードも 0 になる。AI エージェントのように、いつも出力が端末ではない環境で使うと、
「本文が空の issue」と読み違えることがある。

`gh pr view` のヘルプには、同じことが書いてある（「When output is piped or redirected, only comments and reviews are printed.」）。

## 直し方

`--json` で、本文とコメントの両方を指定する。`--json` と `--comments` は一緒に使えない（`specify only one of --comments or --json`）。

```sh
gh issue view <番号> --json title,body,comments
```
