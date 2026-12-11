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

## マージのたびに、上の PR が載せ直される

PR をマージすると、その上の PR は GitHub が自動で main の上に載せ直した。

- 中身（ツリー）は変わらず、コミットの SHA だけが変わる。手元のブランチは `git fetch` したあと、リモートに合わせる。
- 新しい head で CI が走り直すので、次の PR は CI が通るのを待ってからマージする。
- `merge-async` に渡す `sha` は、載せ直されたあとの head の SHA にする。

`gh pr view <番号> --json headRefOid` で今の head を確かめてから渡す。
