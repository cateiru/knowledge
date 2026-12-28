# VRT でブラウザの `new Date()` を固定し、日付のためのマスクをなくす

年齢・「◯日経過」・「きょう」・直近 1 年のグラフ・フォームの日時の初期値のように、撮る日で変わる表示がある画面を VRT で撮る方法。2026年12月に、Playwright 1.66 と React の SPA で確かめた。

## 固定できるもの・できないもの

Playwright の `page.clock.setFixedTime()` は、ブラウザの `Date.now()` と `new Date()` を固定する。`setTimeout` などのタイマーは普段どおり動くため、画面の動作は止まらない。

| 日時を計算する場所 | `setFixedTime` で固定できるか |
| --- | --- |
| ブラウザ（SPA の画面での計算） | できる |
| サーバー（`new Date()`）・DB（`unixepoch()` など） | できない |

ログイン日時や、URL を発行した日時のようにサーバーで決まる値は、固定の文字への置き換えかマスクを続ける。

サーバーで HTML を作るアプリでは、サーバーが計算した文字とブラウザの計算が食い違い、ハイドレーションに失敗するおそれがある。画面での計算がブラウザに寄っているアプリに向く。

## 書き方

`page` の fixture で、ページを開く前に固定する。

```ts
export const test = base.extend({
  page: async ({ page }, use, testInfo) => {
    const now = testInfo.project.metadata?.vrtNow;
    if (typeof now === "string") {
      await page.clock.setFixedTime(now);
    }
    await use(page);
  },
});
```

日時は設定のプロジェクトの `metadata` に置いた。フォームの日時の初期値は端末のタイムゾーンで決まるため、`timezoneId` も固定する。

```ts
use: {
  reducedMotion: "reduce",
  timezoneId: "Asia/Tokyo",
},
```

誕生日のお祝いのように、別の日で撮りたいテストは、テストの中で `setFixedTime()` をもう一度呼べば上書きできる。

## 固定する日の選び方

すでに固定の文字へ置き換えて撮っているなら、**その文字と計算結果が一致する日**を選ぶと、置き換えをやめても画像が変わらない。基準の画像の差分が、マスクを外した所だけになり、確かめやすい。

「きょう」「きのう」の見出しを撮るテストデータも、実行日から求めずに、固定した日の日付で入れられる。流してから撮るまでに日付が変わっても、ずれない。

## 注意すること

- 固定した日とサーバーの本当の日時はずれる。画面がサーバーの日時と比べて計算していないかを、先に確かめる。
- JavaScript で `expires` を付けて書く Cookie は、固定した日が過去だと、書いてすぐ期限切れになるはず（試していない。`Max-Age` なら影響を受けない）。
- マスクを外すと、塗りつぶしていた所が写るため、一度だけまとめて差分が出る。
- 一覧の文字の置き換えが「読み込みを待つ」役目も兼ねていることがある。置き換えを消すときは、待つ処理を残す。

関連: [「きょう」「きのう」のような相対的な日付の表示を VRT で撮る](relative-date-headings-seed.md)、[撮るたびに変わる値を、固定の値に置き換えてからスクリーンショットを撮る](../playwright/replace-dynamic-values-before-screenshot.md)
