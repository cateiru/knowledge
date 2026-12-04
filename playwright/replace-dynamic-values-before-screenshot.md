# 撮るたびに変わる値を、固定の値に置き換えてからスクリーンショットを撮る

2026年12月に、Playwright 1.65 と Next.js 16（React 19）のアプリの VRT・ヘルプ用のスクリーンショットで、発行のたびに変わる URL や、発行日時などを固定の値に置き換えて撮ったときにハマったこと。

## マスクではなく置き換えにした理由

`page.screenshot()` の `mask`（VRT のツールの「この要素を写さない」設定も、中身は同じことが多い）は、要素の位置を塗りつぶす。要素がダイアログの後ろにあっても、塗りはダイアログの**上**に描かれる。

ダイアログを開いた状態を撮ると、後ろのページの日時の欄を塗った四角が、ダイアログの文字の上に重なって写った。ダイアログの後ろにも写る値は、マスクせずに文字を固定の値に置き換えることにした。

## 入力欄の値の置き換えが、撮る前に元に戻る

発行した URL を表示する読み取り専用の入力欄（React の制御された `input`）の値を、`evaluate` で書き換えてから撮った。

```ts
await urlField.evaluate((element: HTMLInputElement) => {
  element.value = "https://<app-domain>/calendar/<example-token>.ics";
});
await capture(page, "calendar-feed-issued");
```

撮った画像には、置き換える前の本物の URL が写っていた。`capture()` の中で、フォーカスの枠が写らないように `document.activeElement.blur()` していたのが原因。フォーカスが外れると React が入力欄を描き直し、`value` が state の値に戻った（ダイアログを開いたときに入力欄にフォーカスが当たっていた）。

先に `blur()` してから置き換えると、置き換えた値で撮れた。

```ts
await page.evaluate(() => {
  if (document.activeElement instanceof HTMLElement) {
    document.activeElement.blur();
  }
});
await urlField.evaluate((element: HTMLInputElement) => {
  element.value = "https://<app-domain>/calendar/<example-token>.ics";
});
await capture(page, "calendar-feed-issued");
```

撮る前の処理（`blur`・フォントの適用など）が DOM を触るなら、置き換えはそのあとに行う。

## 文字の置き換えが、ハイドレーションで元に戻る

ページを開いてすぐ、日時の `dd` の `textContent` を書き換えて撮ると、元の日時のまま写ることがあった。ハイドレーションが終わる前に書き換えると、React が描き直して元に戻るためと考えている。

読み込みが落ち着くまで待ってから置き換え、置き換わったことを確かめてから撮るようにした。

```ts
await page.waitForLoadState("networkidle");
const dates = page.locator('[class*="details"] dd');
await dates.evaluateAll((elements) =>
  elements.forEach((element) => {
    element.textContent = "2026-12-04 12:00";
  }),
);
await expect(dates).toHaveText(["2026-12-04 12:00", "2026-12-04 12:00"]);
```

`networkidle` は Playwright のドキュメントでは推奨されていないので、ハイドレーションを確かめる別の手がかり（クライアントで描くボタンが操作できるようになる、など）があればそちらを待つ方がよい。今回は `toHaveText` で置き換わったことを確かめているので、戻った場合はそこで気づける。

## そのほか

- 撮影した環境のオリジン（`http://localhost:3000` など）も URL に写る。ヘルプに載せる画像では、本番のドメインの見本の URL に置き換えた。
- 「発行」したあとの状態を撮るテストは、テストどうしで状態を引き継ぐので直列（`test.describe.configure({ mode: "serial" })`）にし、最初に前回の残り（発行済み）を片付け、最後に停止して元に戻した。

関連: [ハイドレーション前にスクリーンショットを撮ると、Next.js の「Issue」が出る](screenshot-before-hydration.md)
