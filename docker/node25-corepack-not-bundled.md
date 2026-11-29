# Node.js 25 以降のイメージで `corepack enable` が失敗する

Renovate が Node.js を 24 から 26 に上げる PR（公式 Docker イメージ `node:26.x-bookworm-slim`）を出し、CI がすべて通ったのでマージしたところ、本番用の Docker イメージがビルドできなくなっていた。2026年11月に起きた。

## 症状

Dockerfile の `RUN corepack enable` で止まる。

```text
Step 3/8 : RUN corepack enable
/bin/sh: 1: corepack: not found
The command '/bin/sh -c corepack enable' returned a non-zero code: 127
```

Docker Compose の `command` で `corepack enable && pnpm install` しているサービスも、同じ理由で起動しない。

## 原因

Node.js 25 から、corepack が Node.js 本体に同梱されなくなった。`node:26.13.1-bookworm-slim` の `/usr/local/bin` には `node`・`npm`・`npx` しかない（yarn も入っていない）。

## CI で気づけなかった理由

CI は `pnpm/action-setup` で pnpm を入れていて corepack を使っておらず、Docker イメージのビルドもしていなかった。そのため、テスト・ビルド・VRT はすべて通った。

ベースイメージを上げる PR では、CI が通っていても `docker build` を実際に試し、イメージの中でアプリが動くか（例: Playwright の Chromium が起動するか）まで確かめたほうがよい。

## 対処

npm で corepack を入れてから有効にする。`package.json` の `packageManager` に書いた版の pnpm がそのまま使える。

```dockerfile
# Node.js 25 以降は corepack が同梱されないため、npm で導入してから有効化する
RUN npm install -g corepack@<version> && corepack enable
```

Node.js 26 のイメージには yarn が入っていないので、`npm install -g corepack` が yarn のコマンドと重なって `EEXIST` になることはなかった。

Docker Compose のサービスでも同じようにする。

```yaml
command: >
  sh -c "
    npm install -g corepack@<version> &&
    corepack enable &&
    pnpm install &&
    pnpm start
  "
```

イメージの中で次を実行し、`packageManager` どおりの版が出ることを確かめた。

```sh
docker run --rm <image> sh -c 'node --version && pnpm --version'
```

## corepack の版を Renovate に追従させる

`npm install -g corepack@<version>` の版は、Renovate の標準のマネージャーでは更新されない。regex の customManager を `renovate.json` に足すと、Dockerfile・compose.yaml・手順を書いた Markdown の版をまとめて追従させられる。

```json
{
  "customManagers": [
    {
      "customType": "regex",
      "managerFilePatterns": [
        "/(^|/)Dockerfile$/",
        "/(^|/)compose\\.yaml$/",
        "/(^|/)README\\.md$/"
      ],
      "matchStrings": ["corepack@(?<currentValue>\\d+\\.\\d+\\.\\d+)"],
      "depNameTemplate": "corepack",
      "datasourceTemplate": "npm"
    }
  ]
}
```

設定が正しいかは、Renovate 公式の JSON Schema（`https://docs.renovatebot.com/renovate-schema.json`）に対して ajv で検証した。

```sh
curl -fsSL https://docs.renovatebot.com/renovate-schema.json -o /path/to/renovate-schema.json
npx ajv validate --spec=draft7 --strict=false -s /path/to/renovate-schema.json -d renovate.json
```

`renovate-config-validator` を使うには renovate パッケージ全体を入れる必要があるため、今回は使っていない。
