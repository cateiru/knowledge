# zsh で grep の --include=*.tsx が「no matches found」になり、検索が空振りする

## 症状

zsh で、`grep -r` の `--include` に引用符なしの glob を書くと、grep が動かずに終わる。

```sh
grep -rn "リクエスト" src/features/foo --include=*.tsx
# (eval):1: no matches found: --include=*.tsx
```

2026年12月に、機能を削除したあとの「消し残しがないか」の確認でこれが起き、画面の説明文に古い機能の記述が残っているのを見落とした。あとで VRT の画像で気づいて直した。

## 原因

zsh は、引用符のない `*` を含む語をファイル名の glob として展開する。`--include=*.tsx` に一致するファイル名はないので、zsh の既定（`NOMATCH` オプション）ではエラーにしてコマンド自体を実行しない。

bash では一致しない glob はそのまま渡されるため、bash で動いていたコマンドを zsh で使うと起きやすい。

## 対処

パターンを引用符で囲む。

```sh
grep -rn "リクエスト" src/features/foo --include='*.tsx'
```

ツールの出力をパイプで `head` や `grep -v` に渡していると、エラーの 1 行が見えにくく、「何も見つからなかった」と読み違えやすい。消し残しの確認では次のことに気をつける。

- 出力が空のときは、エラーで止まっていないか（終了コード・`no matches found` の行）を確かめる。
- `--include` を使わずにディレクトリを絞って検索するか、パターンを必ず引用符で囲む。
