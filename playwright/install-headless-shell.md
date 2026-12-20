# Playwright を更新したあとにヘッドレスシェルが見つからないときの対処

2026年11月に確かめた内容。

## 症状

依存の更新で Playwright のバージョンが上がったあと、テストを実行すると、ブラウザーを起動するところで次のように失敗する。

```text
Error: browserType.launch: Executable doesn't exist at ~/.cache/ms-playwright/chromium_headless_shell-<revision>/chrome-headless-shell-linux64/chrome-headless-shell
```

## 原因

Playwright は、バージョンごとに決まったリビジョンのブラウザーを `~/.cache/ms-playwright/` から探す。Playwright を上げると要求するリビジョンも変わるため、前のバージョンで入れたブラウザーがあっても使われない。

ヘッドレスで実行するとき、Chromium は通常の Chromium ではなく `chromium_headless_shell-<revision>` を使う。

## 対処

プロジェクトに入っている Playwright の CLI で、ヘッドレスシェルだけを入れる。

```sh
node_modules/.bin/playwright install chromium-headless-shell
```

- グローバルの `npx playwright` ではなく、プロジェクトの `node_modules/.bin/playwright` を使う。バージョンがずれると、別のリビジョンが入ってしまう。
- ヘッドレスでしか実行しないなら、フルの Chromium (`playwright install chromium`) は入れなくてよい。ヘッドレスシェルだけなら 130MB 程度で済む。
- 古いリビジョンのディレクトリは自動では消えないので、容量が気になるときは `~/.cache/ms-playwright/` を確認する。

## Arch Linux での注意

Arch Linux では次の警告が出るが、Ubuntu 24.04 向けのフォールバックビルドが入り、そのままテストを実行できた。

```text
BEWARE: your OS is not officially supported by Playwright; downloading fallback build for ubuntu24.04-x64.
```

## ブラウザーを入れられないときは、入っているブラウザーを指定する

2026年12月に、ブラウザーがあらかじめ入っていて、`playwright install` で別のリビジョンを入れられない（入れないように言われている）環境で、プロジェクトの Playwright とブラウザーのバージョンが合わず、同じように `Executable doesn't exist` で失敗した。

リポジトリの設定を変えずに、作業用の設定で `launchOptions.executablePath` だけを足して実行すると、テストが通った（[リポジトリの Playwright の設定を変えずに、待ち時間だけ延ばして実行する](extend-config-timeout.md) と同じやり方）。

```ts
// /path/to/scratch/local.config.ts
import base from "/path/to/repo/playwright.config.ts";
import { defineConfig } from "@playwright/test";

export default defineConfig({
  ...base,
  testDir: "/path/to/repo/e2e",
  projects: base.projects!.map((project) => ({
    ...project,
    use: { ...project.use, launchOptions: { executablePath: "/path/to/chromium" } },
  })),
});
```

- Playwright が想定しているのと違うバージョンのブラウザーで動かすことになる。今回は動いたが、プロトコルの違いで動かないこともありうる（推測）。
- 撮ったスクリーンショットは、CI のブラウザーで撮ったものと画素単位では一致しないことがある（推測）。手元では見た目を確かめるだけにして、VRT の比較元にはしない。
