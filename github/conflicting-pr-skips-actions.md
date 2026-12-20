# コンフリクトしている PR では、pull_request の GitHub Actions が起動しない

2026年12月に確かめた。

## 何が起きるか

PR に新しいコミットを push したのに、`gh pr checks` に GitHub Actions のジョブが 1 つも出ないことがあった。
落ちたのではなく、そもそも起動していない。Workers Builds のように GitHub の外で動くチェックだけは、ふつうに動いて結果が出る。

`on: pull_request` のワークフローは、PR のブランチとベースのブランチをマージしたコミットで動く。
ベースのブランチが進んで PR がコンフリクトすると、このマージのコミットを作れないので、ワークフローが起動しない。
エラーも出ないので、「CI が落ちている」「CI が止まっている」ように見える。

## 確かめ方

PR の `mergeable` を見る。`CONFLICTING`（`mergeStateStatus` は `DIRTY`）なら、これが原因。

```sh
gh pr view <番号> --json mergeable,mergeStateStatus
gh run list --branch <ブランチ> --limit 3
```

コミットにどのチェックが付いたかは、次のように調べられる。GitHub Actions（`github-actions`）の check suite がなければ、起動していない。

```sh
gh api repos/<owner>/<repo>/commits/<sha>/check-suites --jq '.check_suites[] | "\(.app.slug) \(.status) \(.conclusion)"'
```

PR を見張るスクリプトで「失敗したチェックがないか」だけを見ていると、起動していないことに気づけない。2026年12月に、ほかの PR が先にマージされてコンフリクトし、AI のレビューは通ったのに CI が一度も動いていない、という状態になった。完了とみなす前に、`mergeable` と、必要なジョブの名前が一覧にあることも確かめる。

## 対処

ベースのブランチを PR のブランチにマージして（または rebase して）コンフリクトを解消し、push する。
`mergeable` が `MERGEABLE` になると、ワークフローが起動する。

Renovate の PR が続けてマージされると、`package.json` や `pnpm-lock.yaml` で簡単にコンフリクトする。
lockfile のコンフリクトは手で直さず、ベースのブランチの lockfile を取ってから作り直すと差分が小さくなる。

```sh
git merge origin/main
# package.json のコンフリクトを手で直す
git checkout --theirs pnpm-lock.yaml
pnpm install --lockfile-only
git diff origin/main -- pnpm-lock.yaml   # 自分の変更に関係するパッケージだけが変わっているか確かめる
```
