# リポジトリの Playwright の設定を変えずに、待ち時間だけ延ばして実行する

2026年12月に確かめた内容。

## 状況

スクリーンショットを撮るための Playwright のスクリプト（1 つの大きなテスト）を、手元の開発サーバーに対して実行すると、途中の `expect(page).toHaveURL(...)` で失敗した。失敗したときの画面（`error-context.md`）を見ると、保存ボタンが「保存中...」のままで、既定の `expect` の待ち時間（5 秒）より保存が遅いだけだった。開発サーバーの初回のコンパイルが遅いのが原因で、スクリプトにも設定にも誤りはない。

リポジトリの設定やスクリプトを、自分の環境の都合で書き換えたくない。

## 対処

作業用の別の場所に設定ファイルを置き、リポジトリの設定を import して、待ち時間だけを上書きする。

```ts
// /path/to/scratch/screenshots.config.ts
import base from "/path/to/repo/playwright.screenshots.config.ts";
import { defineConfig } from "@playwright/test";

export default defineConfig({
  ...base,
  // 相対パスの testDir は、この設定ファイルの場所から解決されてしまうため、絶対パスにする
  testDir: "/path/to/repo/e2e",
  expect: { timeout: 30_000 },
  timeout: 20 * 60_000,
});
```

```sh
cd /path/to/repo
node_modules/.bin/playwright test --config=/path/to/scratch/screenshots.config.ts --output=/path/to/scratch/results
```

- `testDir` などの相対パスは、設定ファイルのある場所から解決される。元の設定の `testDir: "./e2e"` をそのまま引き継ぐと、作業用の場所の `e2e` を探すことになるため、絶対パスで上書きする（今回は最初から絶対パスにしたので、引き継いだときに失敗するところは試していない）。
- `baseURL`・`viewport` など、ほかの設定は spread でそのまま引き継がれる。
- `expect` の待ち時間には、コマンドラインのオプションがない（`playwright test --help` で確かめた。`--timeout` は 1 つのテストの待ち時間）。設定で上書きする。
- 実行はリポジトリのディレクトリで行う。スクリプトが `process.cwd()` 基準でファイルを読み書きしていることがあるため。
- 出力先（`--output`）は、書き込める場所を指定する。リポジトリの `test-results/` がコンテナに作られて root 所有になっていると、書き込めずに失敗する。

これで、途中で止まっていたスクリプトが最後まで通った（約 1 分）。

関連: [Playwright を更新したあとにヘッドレスシェルが見つからないときの対処](install-headless-shell.md)
