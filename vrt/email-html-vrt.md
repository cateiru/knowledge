# メールの HTML を Playwright の VRT で撮る

React Email で作ったお知らせのメール（[React Email のテンプレートを Workers で HTML にして、Email Service で送る](../cloudflare/react-email-on-workers.md)）の見た目を、Playwright と reg-suit の VRT で確かめるようにしたときのメモ（2026年12月）。GitHub Actions の上で、6 枚（3 種類のメール × 2 つの幅）を撮って S3 に上げるところまで動いた。

## サーバーを起動せず、`page.setContent` で読み込む

メールの HTML は、送るときと同じ関数で文字列として作れる。アプリのサーバーを起動する必要はないので、テストの中で HTML を作り、`page.setContent` でそのまま読み込んで撮った。

```ts
import path from "node:path";
import { test, expect, type Page } from "@playwright/test";
import { renderNotificationEmail } from "<email-package>";

const APP_URL = "https://app.example";

async function openEmail(page: Page, html: string) {
  // ロゴなど、アプリのオリジンの画像は、リポジトリの public の画像を返す
  await page.route(`${APP_URL}/icons/**`, (route) =>
    route.fulfill({
      path: path.join(process.cwd(), "public", new URL(route.request().url()).pathname),
    }),
  );
  await page.setContent(html, { waitUntil: "load" });
  await page.evaluate(() => document.fonts.ready);
  // 読み込めなかった画像があれば、壊れた画像を撮る前に失敗させる
  expect(
    await page.evaluate(() =>
      [...document.images]
        .filter((image) => !image.complete || image.naturalWidth === 0)
        .map((image) => image.src),
    ),
  ).toEqual([]);
}

for (const { name, viewport } of [
  { name: "PC", viewport: { width: 800, height: 600 } },
  { name: "スマートフォン", viewport: { width: 390, height: 844 } },
]) {
  test.describe(name, () => {
    test.use({ viewport });
    test("お知らせが1件のメール", async ({ page }) => {
      await openEmail(page, renderNotificationEmail({ /* ... */ appUrl: APP_URL }));
      await page.screenshot({ path: `<actual-dir>/${name}-お知らせが1件のメール.png`, fullPage: true });
    });
  });
}
```

- メールの画像は絶対 URL なので、テストではそのオリジンを `page.route` で横取りして、手元のファイルを返す。存在しないドメイン（`.example`）にしておけば、外に出ていかない。
- `setContent` の `waitUntil: "load"` で画像の読み込みを待ち、`naturalWidth` が 0 の画像がないことも確かめる。壊れた画像のアイコンのまま基準の画像になるのを防ぐため。
- 幅は、メールアプリの本文の表示幅を想定した PC（800px）と、スマートフォン（390px）の 2 つにした。

## アプリの VRT とは分ける

アプリの画面の VRT と同じ reg-suit の結果に混ぜると、メールだけを変えた PR でもアプリの VRT（サーバーの起動とログインを含む重い処理）が動いてしまう。次のものを分けた。

- Playwright の設定ファイル：`testDir` をメール用にし、`webServer` は持たない。
- reg-suit の設定ファイル：`workingDir` と、S3 の `pathPrefix` を分ける。同じ `pathPrefix` だと、アプリの結果とメールの結果がお互いの比較元になってしまう。
- GitHub Actions のジョブ：変更されたファイルでジョブを動かすかを決めているので、メールのパッケージ・テスト・設定・使っている画像のパスを、メールのジョブの条件に入れ、アプリのジョブの条件からは外した（[PR の変更ファイルで、ジョブを実行するかを決めるときの落とし穴](../github/pr-changed-files-job-filter.md)）。

```json
{
  "core": {
    "workingDir": ".reg-email",
    "actualDir": "vrt-screenshots/email/actual",
    "thresholdRate": 0
  },
  "plugins": {
    "reg-keygen-git-hash-plugin": {},
    "reg-publish-s3-plugin": {
      "bucketName": "<bucket>",
      "pathPrefix": "<prefix>/vrt-email"
    }
  }
}
```

- 初めて動かした PR では、比較元がないので全部が「新規」になった（6 枚とも新規、差分 0）。マージしたあとのベースのブランチで撮った画像が、次からの比較元になる見込み（推測。書いた時点ではまだマージしていない）。
- S3 のライフサイクルで古い結果を消している場合は、新しいプレフィックスも対象に足す（[S3 のライフサイクルで消す置き場は、タグではなくプレフィックスで指定する](../aws/s3-lifecycle-prefix-instead-of-tags.md)）。

## 注意

- Chromium で撮った見た目なので、実際のメールアプリ（Gmail・Outlook など）での表示を保証するものではない。メールアプリごとの違いは別に確かめる必要がある。
- 手元で実行するときに、入っているブラウザーとプロジェクトの Playwright のバージョンが合わなかった。そのときの対処は [Playwright を更新したあとにヘッドレスシェルが見つからないときの対処](../playwright/install-headless-shell.md) に書いた。
