# zsh で、変数に入れたコマンドが「command not found」になる

2026年11月に確かめた。

## 何が起きるか

bash のつもりで次のように書くと、zsh では失敗する。

```sh
N="node --some-flag"
$N script.mts
# zsh: command not found: node --some-flag
```

zsh は既定で、変数を展開した結果を空白で単語に分割しない（`SH_WORD_SPLIT` が無効）。そのため、`node --some-flag` という名前のコマンドを 1 つ探してしまう。

## 対処

関数か配列にする。

```sh
N() { node --some-flag "$@"; }
N script.mts

args=(-F "name=a b" -F "x=1")
curl "${args[@]}" <url>
```

## ファイルの一覧を変数に入れたときも同じ

コマンドの出力を変数に入れ、そのまま別のコマンドに渡しても、zsh では分割されない。

```sh
files=$(git grep -l 'pattern' -- '*.css')
sed -i 's/a/b/' $files
# sed: <改行でつないだ全体> を読み込めません: そのようなファイルやディレクトリはありません
```

改行を含む 1 つの名前として渡されるため、ファイルが見つからない（2026年11月に確かめた）。一覧はパイプで `xargs` に渡すと、zsh か bash かを気にせずに済む。ファイル名に空白があってもよいよう、NUL 区切りにする。

```sh
git grep -l -z 'pattern' -- '*.css' | xargs -0 sed -i 's/a/b/'
```

## for で回す一覧も分割されず、後続のコマンドが違う対象に働く

空白で区切った一覧を変数に入れて `for` で回しても、zsh では 1 回しか回らない。

```sh
keep="a b c"
for k in $keep; do git add -- "images/$k.png"; done
# fatal: pathspec 'images/a b c.png' did not match any files
```

2026年12月に、「残すファイルを `git add` してから、残りの変更を `git checkout` で戻す」という手順を 1 回で実行し、`git add` が空振りしたまま、残すつもりのファイルまで元に戻してしまった。

- 一覧は配列にする（`keep=(a b c)`）。`for k in $keep` で 1 つずつ回る。
- 変更を捨てるコマンドは、選んだ結果（`git diff --cached --name-only`）を見てから別に実行する。作り直しに時間がかかるファイルは、先に別の場所へ控えておく。
