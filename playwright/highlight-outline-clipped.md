# スクリーンショットで要素を囲んだ outline が、横スクロールの並びの中で切れる

## 起きたこと

説明用のスクリーンショットで、押す場所を示すために、ボタンへ `outline` を付けて撮っていた。

```ts
await button.evaluate((element) => {
  element.style.outline = "3px solid #e8590c";
  element.style.outlineOffset = "3px";
});
```

ほとんどの画像では問題なかったが、横にスクロールするボタンの並びの中にあるボタンだけ、枠の上・下・左が細く、右だけ元の太さになっていた。

## 原因

`outline` はレイアウトに影響しないが、祖先の `overflow` では切り取られる。枠が外へ出る長さは「太さ + `outline-offset`」で、上の例では 6px になる。並びの余白（`padding`）は 4px だったため、はみ出した 2px が切れていた。

`overflow-x: auto` だけを書いていても、`overflow-y` の計算値が `visible` から `auto` に変わるため、上下も切り取られる。右だけ切れなかったのは、並びの右側に空きがあったため。

## 直し方

撮る間だけ、並びの `overflow` を `visible` にする。並びの中身が幅に収まっていれば、配置は変わらない。撮ったあとは元に戻す。

```ts
const list = button.locator("..");
await list.evaluate((element) => {
  (element as HTMLElement).style.overflow = "visible";
});
await page.screenshot({ path: "example.png" });
await list.evaluate((element) => {
  (element as HTMLElement).style.overflow = "";
});
```

中身が幅からはみ出している並びでは、隠れていた要素まで写るので使えない。そのときは `outline-offset` を小さくして、余白に収める（こちらは試していない）。

## あわせて確かめること

同じ理由で、キーボード操作のフォーカスの枠も切れることがある。並びの余白が「フォーカスの枠の太さ + 隙間」以上あるかを見る。今回は 2px + 1px = 3px で、4px の余白に収まっていたため、CSS は直さなかった。
