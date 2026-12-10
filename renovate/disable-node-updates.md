# Renovate で Node.js の更新を止める

Renovate の `config:recommended` を使っていると、Node.js のバージョンは「Update Node.js to vX」という PR で更新される。パッチ・マイナーを自動マージにしていると、`.node-version` が知らないうちに上がっていく。これを止め、Node.js は手で上げるようにしたときのメモ（2026年12月）。

## どのファイルが更新されていたか

過去の「Update Node.js」の PR を `gh pr view <番号> --json files` で見て確かめた。

- パッチ・マイナー（`26.14.0` → `26.15.0` など）は `.node-version` だけを更新していた。
- メジャー（`24` → `26`）の PR は、`.node-version` と `Dockerfile` の `FROM node:24-slim` に加えて、`package.json` の `@types/node`（`^24` → `^26`）も同じ PR で更新していた。

`Dockerfile` が `node:26-slim` のようにメジャーだけのタグなので、`Dockerfile` が変わるのはメジャーのときだけになる。

## 設定

`renovate.json` の `packageRules` に次のルールを足す。

```json
{
  "description": "Node.js（.node-version と Dockerfile の node イメージ）は Renovate で更新しない。上げるときは手で上げる",
  "matchDatasources": ["node-version", "docker"],
  "matchPackageNames": ["node"],
  "enabled": false
}
```

- `.node-version` は nodenv マネージャーが読み、datasource は `node-version`（Renovate のドキュメントの nodenv マネージャーのページで確認）。
- `Dockerfile` のイメージは datasource が `docker` になる。
- 「Node.js」という名前でまとめているのは `config:recommended` に含まれる `group:nodeJs` プリセットで、`matchDatasources: ["docker", "node-version"]` と、名前が `node` で終わるもの（`calico/node`・`kindest/node` などを除く）を対象にしている（ドキュメントのプリセット一覧の要約で確認。原文の JSON は読み切れていない）。上のルールはこれにならい、名前を `node` だけに絞った。

## 注意すること

- `@types/node` は別のパッケージなので、このルールでは止まらない。Node.js を止めたあとは、`@types/node` のメジャーの更新は単独の PR として来るはず（推測。まだ来ていない）。
- メジャーの PR に `@types/node` が混ざっていたのは、ブランチ名が同じ（`renovate/node-26.x`）になったためと思われる。Renovate はブランチ名を作るときに依存の名前から `@types/` を取り除くので、`node` と `@types/node` の同じメジャーが 1 つのブランチにまとまる（推測。ブランチ名が `renovate/node-26.x` だったことだけ確かめた）。
- ルールを足した設定でマージしたあと、実際に Node.js の PR が作られなくなったかはまだ確かめていない。Dependency Dashboard の issue に設定のエラーが出ていないかを見る。
- 設定の検証は `npx --yes -p renovate renovate-config-validator --strict renovate.json` でできるが、Renovate 本体をまるごとダウンロードする。今回は実行していない。

## 手で上げるとき

`.node-version` と `Dockerfile` の `FROM node:<メジャー>-slim` をそろえて書き換える。CI で `actions/setup-node` に `node-version-file: ".node-version"` を渡していれば、CI も同じバージョンになる。
