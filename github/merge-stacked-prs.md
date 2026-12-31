# 積み上げ PR（スタック）をマージする

base を前の PR のブランチにした積み上げ PR を、上から順に 1 本ずつマージしたときの記録（2026年12月）。

## マージの方式はマージコミットにする

squash でマージすると、次の PR のブランチには前の PR の元のコミットが残り、main とは別の履歴になる。
次の PR の差分に前の PR の変更が出るので、載せ直しが要る。マージコミットなら、前の PR のコミットが
そのまま main に入るので、次の PR の差分はその PR の変更だけになる。

リポジトリの設定で「Automatically delete head branches」を有効にしておくと、マージした PR のブランチが
消え、次の PR の base が自動で main に変わった。

## `gh pr merge` が使えない

GitHub がスタックとして扱っている PR は、`gh pr merge` も同期の REST（`PUT /repos/{owner}/{repo}/pulls/{n}/merge`）も
次のエラーで断られた。

```text
GraphQL: This pull request is part of a stack and must be merged using the asynchronous merge REST API.
```

```text
Merging stacked PRs via this endpoint is not supported. Use the asynchronous merge endpoint instead. (HTTP 403)
```

非同期のマージの API（`merge-async`）を使う。head の SHA を指定しておくと、マージを頼んでから実行されるまでに
push されたときは取り消される。

```sh
gh api -X PUT repos/<owner>/<repo>/pulls/<番号>/merge-async \
  -f merge_method=merge -f merge_action=direct_merge -f sha=<head の SHA>
# => {"status":"pending","details":{"uuid":"<UUID>", ...}}

gh api repos/<owner>/<repo>/pulls/<番号>/merge-async/<UUID>
# => {"status":"merged","details":{"sha":"<マージコミットの SHA>"}}
```

- `status` は `pending`・`merged`・`enqueued`（マージキューに入った）・`failed` のどれか。数秒で `merged` になった。
- GitHub のドキュメントによると、スタックの PR では、その PR より下（main 側）の開いている PR もまとめてマージされる。
  一番下の PR から 1 本ずつマージすれば、ほかの PR を巻き込まない。

### ふつうの `gh pr merge` で済んだこともある

base を前の PR のブランチにしただけの 2 本の PR は、`gh pr merge <番号> --merge --match-head-commit <SHA>` でそのままマージできた
（2026年12月、gh 2.108.0）。下の PR をマージすると、上の PR の base は自動で main に変わり、head は載せ直されなかった。
head が同じなので、すでに通っていた CI とレビューの結果もそのまま使えた。

違いは、GitHub がその PR をスタックとして扱っているかどうかだと考えられる（確かめてはいない）。
先に `gh pr merge` を試し、`part of a stack` で断られたら `merge-async` を使えばよい。

## マージのたびに、上の PR が載せ直される

PR をマージすると、その上の PR は GitHub が自動で main の上に載せ直した。

- 中身（ツリー）は変わらず、コミットの SHA だけが変わる。手元のブランチは `git fetch` したあと、リモートに合わせる。
- 新しい head で CI が走り直すので、次の PR は CI が通るのを待ってからマージする。
- `merge-async` に渡す `sha` は、載せ直されたあとの head の SHA にする。

`gh pr view <番号> --json headRefOid` で今の head を確かめてから渡す。

## 載せ直しが途中の PR で止まることがある

2026年12月に、長いスタックの下から 1〜数本をマージしたとき、載せ直しが途中の PR で止まることが続けて 2 回あった。止まった PR は `CONFLICTING` になり、その上の PR は載せ直されず、古い履歴のまま残った。

止まったのは 2 回とも、下のブランチの修正を `git merge` で取り込み、そのときのコンフリクトを手で直した PR だった。載せ直しはマージコミットを引き継がないので、直した内容が失われて、同じ場所でまたぶつかったのだと考えられる（GitHub の側の記録は見ていない）。

直し方は、下の「スタックから外れたブランチ」と同じ。1 つ下のブランチの、載せ直しの前と後の中身が同じことを確かめてから、止まった PR のブランチで `git merge -s ours origin/<1 つ下のブランチ>` を実行して push する。上の PR のブランチは触らなくてよい。止まった PR の元のコミットを含んでいるので、コンフリクトしないままだった。

```sh
# すべての PR が MERGEABLE に戻ったかを見る
gh pr list --limit 50 --json number,mergeable,baseRefName \
  --jq 'sort_by(.number) | .[] | "\(.number) \(.mergeable) → \(.baseRefName)"'
```

## スタックから外れたブランチは、載せ直されない

載せ直されるのは、GitHub がスタックとして扱っている PR だけだった。スタックの一番上のブランチを base にした下書きの PR は載せ直されず、base が main に変わったあとにコンフリクトした。中身は合っているのに、載せ直しの前と後で同じ変更が別のコミットになり、履歴が分かれたため。

積んだときの土台と今の main の中身が同じなら、履歴だけをつなげば済む。先に、同じであることを確かめる。

```sh
# <旧土台> は、このブランチを切ったときの、下のブランチの先頭のコミット
git diff --quiet <旧土台> origin/main && echo "中身は同じ"

tree=$(git rev-parse 'HEAD^{tree}')
git merge -s ours origin/main
[ "$(git rev-parse 'HEAD^{tree}')" = "$tree" ] && echo "取り込んでも中身は変わらない"

# この PR の変更だけが出ることを確かめる
git diff origin/main --stat
```

- `-s ours` は、相手の変更をすべて捨てて、履歴だけをつなぐ。`git diff --quiet` で差が出たとき（main にほかの変更が入ったあとなど）に使うと、その変更を打ち消してしまう。差があるときは、ふつうにマージしてコンフリクトを直す
- force push が要らないので、レビューのコメントが付いたコミットも残る
