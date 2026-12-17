# 選んだ定型の内容がフォームに入ったことを、動きで知らせる

「プリセットを選ぶと、フォームの複数の欄がまとめて埋まる」画面では、欄の値が一瞬で変わるだけだと、入力されたことに気づきにくい。埋まった欄のまとまりを一時的に光らせると、ひと目でわかる。React と CSS のアニメーションだけで作れる。2026年12月に作って確かめた。

## key を作り直して、選ぶたびに再生する

CSS のアニメーションは、要素が DOM に入ったときに 1 回だけ流れる。同じプリセットを選び直したときも流すには、埋めた行の `key` を毎回新しくして、要素を作り直させる。

```tsx
const applyPreset = (preset: Preset) => {
  setRows(
    preset.items.map((item) => ({
      key: crypto.randomUUID(),
      isFromPreset: true,
      ...toRow(item),
    })),
  );
};
```

最初から表示している行や、あとから手で足した行は光らせたくないので、行に `isFromPreset` を持たせ、`data-from-preset` 属性が付いた行だけに当てる。

## キーフレームの終わりを書かない

```css
.card[data-from-preset] {
  animation:
    cardEnter 360ms cubic-bezier(0.16, 1, 0.3, 1) backwards,
    cardGlow 1400ms ease-out backwards;
}

.card[data-from-preset]:nth-child(2) {
  animation-delay: 80ms;
}

@keyframes cardEnter {
  from {
    opacity: 0;
    translate: 0 12px;
  }
}

@keyframes cardGlow {
  from,
  35% {
    background: color-mix(in srgb, var(--accent) 28%, var(--bg));
    box-shadow: inset 0 0 0 2px var(--accent);
  }
}
```

- `to` を省くと、その要素の普段の値へ戻る。普段の背景色をキーフレームに書き写さなくて済み、テーマを切り替えてもずれない。
- `both` ではなく `backwards` にする。遅らせているあいだは最初のコマで待たせつつ、終わったあとにアニメーションの値を残さない。
- 縁取りは `border` ではなく内側の `box-shadow` にすると、大きさが変わらない。

## 動きを減らす設定では、色の変化だけ残す

`prefers-reduced-motion: reduce` で `animation: none` にすると、ほかに印がない画面では何も伝わらなくなる。位置の動きだけを外し、背景色の変化は残す。

```css
@media (prefers-reduced-motion: reduce) {
  .card[data-from-preset] {
    animation: cardGlow 1400ms ease-out backwards;
  }
}
```

## 選んだボタンにも印を残す場合

光るだけで足りることも多く、印まで付けるとうるさく見えることがある。どの定型を選んだかをあとから確かめたい画面でだけ付ける。

選んだボタンの枠とチェックは、「最後に選んだ ID」と「今の入力がその内容と同じか」から、描画のたびに計算する。欄を変える処理のそれぞれで印を消して回るより漏れがなく、値を元に戻せば印も戻る。定型に含まれない欄（毎回変わる実測値など）は比べない。

## 読み上げ

- 視覚的に隠した `role="status"` の要素を最初から置いておき、選んだときに文を入れる。同じものを選び直すと文が変わらないため、中の要素の `key` も毎回変えて差し替える。
- ボタンに印を付けるなら、`aria-describedby` に、その要素の ID を指定する。押すたびに切り替わるボタンではないので、`aria-pressed` は付けない。

実際のスクリーンリーダーでの読み上げは確かめていない。

## 横スクロールの中のボタンに、角からはみ出すチェックを付ける

`overflow-x: auto` の並びは、上下左右ともはみ出した部分を切る。チェックをボタンの角から 4px はみ出させるなら、並びに 4px 以上の `padding` が要る。さらに、端のボタンが見える位置まで自動でスクロールしたときは、`padding` の分が画面の外に残ってチェックの端が切れた。並びに `scroll-padding-inline` を同じ幅で付けると切れなくなった。
