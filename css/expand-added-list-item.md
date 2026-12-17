# 並びに足した要素を、高さを 0 から広げながら出す

「追加する」を押してカードを 1 枚足すとき、下のボタンなどが一瞬で飛ばないよう、カードの高さを 0 から広げて押し下げる。高さを測る JavaScript を使わず、CSS だけで行う（2026年12月に Chromium と Firefox で確認。Safari は未確認）。

## 作り方

カードを 2 枚の枠で包む。外側は 1 行だけの grid、内側は縮められる枠にする。

```html
<div class="slot" data-added>
  <div class="inner">
    <fieldset class="card">...</fieldset>
  </div>
</div>
```

```css
.list {
  --gap: 16px;
  display: flex;
  flex-direction: column;
  gap: var(--gap);
}

.slot {
  display: grid;
  grid-template-rows: 1fr;
}

.inner {
  min-height: 0;
}

.slot[data-added] {
  animation: open 320ms cubic-bezier(0.16, 1, 0.3, 1) backwards;
}

.slot[data-added] .inner {
  animation: clip 320ms;
}

.slot[data-added] .card {
  animation: pop 420ms cubic-bezier(0.34, 1.56, 0.64, 1) backwards;
}

@keyframes open {
  from {
    grid-template-rows: 0fr;
    margin-top: calc(-1 * var(--gap));
  }
}

@keyframes clip {
  from,
  to {
    overflow-y: clip;
  }
}

@keyframes pop {
  from {
    opacity: 0;
    scale: 0.94;
    translate: 0 -16px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .slot[data-added],
  .slot[data-added] .inner,
  .slot[data-added] .card {
    animation: none;
  }
}
```

## 注意すること

- **カードに直接 `min-height: 0` を付けても、0 までは縮まない**。カードの上下の余白（padding）の分が残る。余白のない枠を 1 枚はさむ。
- **`gap` は、足した瞬間に空く**。高さを 0 から始めても、間隔の分だけ下の要素が飛ぶ。`margin-top` を間隔と同じだけの負の値から始めて打ち消す。
- **切り取りは、広がっているあいだだけにする**。ずっと `overflow: hidden` にすると、中の入力欄のフォーカスの枠や影が切れる。`from, to` に同じ値を書いた別のアニメーションを付けると、その時間だけ効く。`overflow-y: clip` なら、少し行き過ぎて大きくなった分の左右は切れない。
- **足した要素だけに印を付ける**。最初からある要素や、別の操作でまとめて入れ替えた要素まで動かさないよう、足したときにだけ `data-added` を付ける。`key` が変わらなければ、再描画でアニメーションはやり直されない。
- 枠で包むと、カードどうしが兄弟でなくなる。`.card:nth-child(2)` のように順番で遅らせていた指定は、枠のほうの `nth-child` に直す。

## 確かめ方

ボタンを押してから `requestAnimationFrame` ごとに、下の要素の `getBoundingClientRect().top` を記録する。最初の値が押す前と同じ（0px）で、最後まで飛ばずに増えていけばよい。動きを減らす設定（Playwright の `reducedMotion: "reduce"`）では、最初のコマから最後の位置になる。
