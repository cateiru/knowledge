# gh の statusCheckRollup には、取り消された古い CI も残る

いくつもの PR の CI をまとめて確かめるときの注意点。2026年12月に、実際の PR で確かめた。

`gh pr view <番号> --json statusCheckRollup` は、同じコミットに対する同じ名前のチェックを、実行した回数だけ返す。PR を作った直後に実行が置き換わる（`concurrency` の `cancel-in-progress`）と、`CANCELLED` と `SUCCESS` の両方が並び、「成功していないもの」を探すと、通っている PR も引っかかる。

```sh
gh pr view <番号> --json statusCheckRollup \
  --jq '[.statusCheckRollup[] | select(.name == "ci")] | map({conclusion, startedAt})'
```

通っているかを知りたいだけなら、名前ごとに最新のものだけを出す `gh pr checks <番号>` を使う。

JSON で処理したいときは、名前ごとに `startedAt` が最も新しいものだけを残す。

```sh
gh pr view <番号> --json statusCheckRollup --jq '
  [.statusCheckRollup[] | {name: (.name // .context), result: (.conclusion // .state), startedAt}]
  | group_by(.name) | map(max_by(.startedAt))
  | .[] | select(.result != "SUCCESS" and .result != "SKIPPED") | "\(.name) \(.result)"'
```
