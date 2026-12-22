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

ページを開いてすぐ、日時や経過日数の `textContent` を書き換えて撮ると、元の値のまま写ることがあった。ハイドレーションが終わる前に書き換えると、React が次のエラーを出し、ページをルートから描き直して元の値に戻すのが原因だった（React 19 で確認）。

```text
Hydration failed because the server rendered text didn't match the client.
```

描き直すと、`<head>` のスクリプトが `<html>` の `style` に入れた CSS 変数なども消える。その値を使ってレイアウトしていると、値だけでなく本文の位置もずれる。「文字が戻る」と「横にずれる」が同時に起きたら、この描き直しを疑う。

### 文字は書き換えず、CSS で見せる

元の文字を DOM に残したまま隠し、擬似要素で固定の文字を出すと、ハイドレーションの前でも後でも同じ画像になる。待つ必要もない。

```ts
export async function showFixedText(locator: Locator, text: string) {
  await locator.evaluate((element, fixedText) => {
    const { fontSize } = getComputedStyle(element);
    element.setAttribute("data-fixed-text", fixedText);
    const selector = `[data-fixed-text="${CSS.escape(fixedText)}"]`;
    const style = document.createElement("style");
    style.textContent = `
      ${selector} { font-size: 0 !important; }
      ${selector}::before { content: attr(data-fixed-text); font-size: ${fontSize}; }
    `;
    document.head.appendChild(style);
  }, text);
}
```

- 文字だけを持つ要素に使う。同じ要素に 2 回使うと、2 回目は文字の大きさを 0 と読んでしまう。
- 足した属性について、開発モードの React が「属性が一致しない」とコンソールに警告を出すが、描き直しは起きない。
- 試したページでは、ハイドレーション後に `textContent` を書き換えた画像と 1 バイトも違わず、基準画像の更新は要らなかった。

### うまくいかない・勧めない方法

- 書き換えた直後に `toHaveText` で確かめる：元に戻る前に通ってしまう。
- `waitForLoadState("networkidle")` を待つ：通信が静かになったことしか分からず、ハイドレーションが終わった保証にならない。
- 要素に React の内部のキー（`__reactFiber$...`）が付くのを待つ：キーは描画の途中で付くため、確定したとは限らない。React の内部にも依存する。
- サーバーの時計だけを固定する：DB の時計（SQLite の `unixepoch()` など）やブラウザの時計とずれ、期限の判定などに影響するおそれがある（検討だけで、試していない）。

### 再現のしかた

手元では速くて再現しにくい。JavaScript の応答を遅らせても、`page.goto` が `load` まで待つので再現しなかった。CPU を絞ると再現した。

```ts
page.on("pageerror", (error) => console.log(error.message));
const cdp = await page.context().newCDPSession(page);
await cdp.send("Emulation.setCPUThrottlingRate", { rate: 20 });
```

書き換えてから数秒待って撮り、直す前と後の画像のハッシュを比べると、直ったことを確かめられる。

## そのほか

- 撮影した環境のオリジン（`http://localhost:3000` など）も URL に写る。ヘルプに載せる画像では、本番のドメインの見本の URL に置き換えた。
- 「発行」したあとの状態を撮るテストは、テストどうしで状態を引き継ぐので直列（`test.describe.configure({ mode: "serial" })`）にし、最初に前回の残り（発行済み）を片付け、最後に停止して元に戻した。

関連: [ハイドレーション前にスクリーンショットを撮ると、Next.js の「Issue」が出る](screenshot-before-hydration.md)
