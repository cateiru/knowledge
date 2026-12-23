# View Transition の途中で撮ると、ページの中身がモーダルの上に重なって写る

2026年12月、Next.js（React の `<ViewTransition>`）のアプリで確かめた内容。

## 起きたこと

ログイン直後に開くモーダルを Playwright で撮ったら、背景にあるはずのカードが、モーダルの上に重なって写った。同じ画面を何度か撮ると、正しく写ることのほうが多かった。

ページの中身には、移動のときにクロスフェードするための `view-transition-name` が付いていた。View Transition の間は、名前の付いた要素が `root` とは別の画像として撮られ、`root` の画像の上に重なる。モーダルは `root` の側に入っていたため、`z-index` に関係なく、ページの中身より下になった。

- モーダルが見えるのを待つだけでは足りない。DOM の上では表示されていて、`toBeVisible()` は通る。
- 動きを減らす設定（`reducedMotion: "reduce"`）でアニメーションを `none` にしていても起きた。View Transition そのものは行われるため。
- `page.screenshot({ animations: "disabled" })` を付けていても起きた。

## 対処

撮る前に、動いている View Transition がなくなるのを待つ。

```ts
await page.waitForFunction(
  () => !("activeViewTransition" in document && document.activeViewTransition),
);
```

`document.activeViewTransition` がないブラウザでは、待たずに通る。これを入れて撮り直すと、重なりはなくなった（撮り直しは 1 回だけで、必ず防げることまでは確かめていない）。

## 本物の画面で起きる不具合かを見分ける

スクリーンショットだけでは、撮影の都合か本当の不具合かがわからない。`document.startViewTransition` を `addInitScript` で包み、`finished` までの時間を記録すると、変更の前後で比べられる。

```js
await context.addInitScript(() => {
  const original = document.startViewTransition;
  window.__transitions = [];
  document.startViewTransition = function (...args) {
    const start = performance.now();
    const transition = original.apply(this, args);
    const entry = {};
    window.__transitions.push(entry);
    transition.finished.finally(() => {
      entry.duration = Math.round(performance.now() - start);
    });
    return transition;
  };
});
```

今回は変更の前後とも 300ms 以内に終わっていて、変更による違いはなかった。

関連：[Playwright で View Transition のアニメーションを確かめる](check-view-transition-animations.md)
