# zsh で git show $SHA:src/... のパスが欠ける

## 症状

zsh で、コミットを入れた変数のすぐ後ろに `:` とパスを書くと、別の文字列になる。

```sh
SHA=abc
echo $SHA:src/a/b/graphql.ts
# abc
echo "$SHA:src/a/b/graphql.ts"
# abc
echo $SHA:lib/a.ts
# abcib/a.ts
echo $SHA:docs/a.md
# abc:docs/a.md
```

`git show $SHA:src/a.ts > src/a.ts` のように書くと、`git show` は失敗し、リダイレクト先のファイルは空になる。2026年12月に、ブランチを分け直す作業でこれが起き、空になったファイルをそのままコミットした。テストが落ちて気づいた。

## 原因

zsh は、変数の後ろの `:` を、値を加工する修飾子の始まりとして読む。`:s` は置き換え（`:s/左/右/`）、`:l` は小文字にする、`:t` はパスの最後の部分、`:a` は絶対パスにする、など。`:src/...` は「`r` で区切った置き換え」と解釈される。

- **引用符で囲んでも防げない。**
- 修飾子にない文字で始まるパス（上の `docs/`）ではそのまま渡るため、うまくいく場合と失敗する場合がある
- bash では起きない

## 対処

変数の名前を波かっこで区切る。

```sh
git show "${SHA}:src/a.ts"
```

別のコミットのファイルを取り出すだけなら、パスを分けて渡せる `git checkout` のほうが間違えにくい。失敗しても、今のファイルは空にならない。

```sh
git checkout "$SHA" -- src/a.ts
```
