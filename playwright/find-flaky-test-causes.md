# まれに落ちる E2E・VRT の原因を探して直す

2026年12月に、Playwright の E2E と VRT で、まれに落ちるテストの原因を CI のログから探したときのメモ。

## 調べ方

- 失敗したジョブだけでなく、**成功したジョブのログも見る**。`retries` を付けていると、やり直しで通ったテストは `flaky` と表示されてジョブは成功する。
- テストごとに回数を数え、CI の構成を変えた時点で期間を分ける。今回は、CI のサーバーを開発サーバーから本番と同じビルドに変えた後、ほとんどの揺れが出なくなっていた。直す前に、今も起こるものかを確かめる。
- 失敗したときの画面（`error-context.md` やトレース）で、「何が見えていたか」を読む。落ちた行よりも前の操作が原因のことがある。

## 見つかった原因

### 送信の終わりを待たずに `page.goto()` した

削除のボタンを押した直後に別の画面を開くと、送った通信が取り消されることがある。消えなかったデータが残り、**ずっと後の手順**で落ちるため、落ちた行を見ても原因がわからない。

```ts
await dialog.getByRole("button", { name: "削除する" }).click();
// 消えたことを確かめてから移る
await expect(item).toHaveCount(0);
await page.goto("/path/to/next");
```

### 前の画面にもあるボタンを押した

SPA では、URL が中身より先に変わる。検索した後に `toHaveURL(/q=/)` だけを待つと、検索前の一覧にも同じ商品があるときは、そのボタンを押せてしまう。一覧が検索結果に置き換わる瞬間に当たると、押したことにならない。

検索の後にしか出ないもの（「1件の候補」のような件数の見出し）を待つ。`getByRole` の `name` は部分一致で、「1件の候補」は「11件の候補」にも当たるため、`exact: true` を付ける。

### `locator("svg").first()` がアイコンに当たった

グラフが描かれるのを `page.locator("svg").first()` で待つと、先に出ているヘッダーのアイコンに当たって、待たずに進む。空のグラフを撮ることがあった。グラフの入れ物と、中の点まで絞って待つ。

```ts
await expect(page.locator('[class*="canvas"] svg circle').first()).toBeVisible();
```

グラフのアニメーションが終わるのを `waitForTimeout()` で待つ代わりに、`reducedMotion: "reduce"` で撮れば、動きを減らす設定に対応したグラフは最初から最後の形で描かれる。

### やり直しても、前の失敗の残りで落ち続けた

後片付けの前に失敗すると、作ったデータが残る。件数を確かめるテストは、やり直しても同じ所で落ちる。`testInfo.retry > 0` のときに、先に片付ける。

## 再現のしかた

- CPU を絞る（CDP の `Emulation.setCPUThrottlingRate`）と、描画の遅れによる競合が出やすい。ただし、今回は 4〜6 倍では 1 件も落ちなかった。
- 送信が取り消される競合は、API の応答を遅らせると毎回再現した。

  ```ts
  await page.route("**/path/to/api", async (route) => {
    await new Promise((resolve) => setTimeout(resolve, 800));
    await route.continue().catch(() => {});
  });
  ```

- 一瞬だけの競合は、どちらの方法でも再現しなかった。そのときは、失敗したときの画面から原因を判断する。

関連: [ページを開いた直後にボタンを押すと、ハイドレーション前でダイアログが開かない](press-before-hydration.md)、[View Transition の途中で撮ると、ページの中身がモーダルの上に重なって写る](wait-view-transition-before-screenshot.md)、[ページ全体のスクリーンショットに、遅延読み込みの画像を写す](lazy-images-full-page-screenshot.md)
