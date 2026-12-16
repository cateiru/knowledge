# ページを移動するとき、一覧のアイコンを移った先の見出しまで動かす

一覧のカードのリンクを押すと、カードのアイコンが、移った先のページの見出しのアイコンの位置まで動くようにした。React の `<ViewTransition>` に同じ名前を付けるだけで済み、アニメーションのライブラリは要らない。2026年12月に Next.js 16.5（App Router）と React 19.3 で、ローカルの Chromium（`next dev`）で確かめた。Safari・Firefox では試していない。

## 実装

押す側と移った先の両方で、同じ `name` の `<ViewTransition>` でアイコンを包む。Server Component でも使える。

```tsx
import { ViewTransition } from "react";

/** 両方のページで同じ props を使う */
export function iconTransition(key: string) {
  return { name: `record-icon-${key}`, share: "record-icon", default: "none" } as const;
}

// 一覧のカードと、移った先の見出しの両方で
<ViewTransition {...iconTransition("weight")}>
  <Icon aria-hidden="true" />
</ViewTransition>
```

- `name` が同じものが「消える側」と「現れる側」にそろうと、`share` のクラスが付いて位置と大きさが補間される。
- `default: "none"` を付けないと、絞り込みやページ送りなど関係のない遷移でも動く。`default: "none"` にしたときは `share` を必ず書く（書かないと動かなくなる）。
- 名前は同じページの中で重ならないようにする。
- `::view-transition-*` は CSS Modules（pure モード）に書けないので、グローバルな CSS に置く。

```css
::view-transition-group(.record-icon) {
  animation-duration: 400ms;
  animation-timing-function: cubic-bezier(0.2, 0, 0, 1);
}

/* 動かす先が画面の外のとき、前のアイコンがその場に残らないようにする */
::view-transition-old(.record-icon):only-child {
  display: none;
}

@media (prefers-reduced-motion: reduce) {
  ::view-transition-group(.record-icon),
  ::view-transition-new(.record-icon) {
    animation: none;
  }

  ::view-transition-old(.record-icon) {
    display: none;
  }
}
```

## 動かしてみてわかったこと

### ページ全体はクロスフェードしない

View Transition の既定では、`root`（ページ全体）がクロスフェードし、そのあいだクリックも受け付けない。素の `document.startViewTransition` ではこれを CSS で止める必要がある。

`<ViewTransition>` を使った今回の遷移では、React が自動で `root` を対象から外していた。`react-dom` の中で、`::view-transition-group(root)` を透明にし、`::view-transition` の大きさを 0 にするアニメーションを当てている。そのため、アイコン以外はすぐに切り替わり、動いているあいだもリンクを押せた。`root` の動きを止める CSS や `pointer-events: none` は書かなくてよかった。

`document.getAnimations()` の一覧には `::view-transition-old(root)` のフェードアウトが出るが、親の group が透明なので見えない。

### ブラウザバックでは動かない

戻る・進む（`popstate`）では、React が遷移のアニメーションを飛ばす。iOS のスワイプで戻る動きと重なる心配がない。パンくずなどの `<Link>` で戻ったときは新しい移動なので、逆向きに動く。追加の実装はいらない。

### 動かす先が画面の外にあるとき

React は画面の外にある要素を組にしない。そのため、リンクで戻った先のカードが画面の下に隠れていると、見出しのアイコンだけが「消える要素」になる。新しいページの上に、前のアイコンがその場で薄くなっていく様子が残って見えた。上の `:only-child` の規則で消した。

### 最初の 1 フレームだけ隠れている要素へも動く

移った先のカードが、`localStorage` を読むまでの 1 フレームだけ `visibility: hidden` になっていても、正しい位置まで動いた。`::view-transition-new` は撮った画像ではなく生きた表示なので、次のフレームで見えるようになる。`localStorage` の値でカードの位置が変わる場合も、`useLayoutEffect` の中で切り替えていれば、最後の位置にぴったり重なった。

### 文字を動かすときは、箱の幅を文字に合わせる

一覧の名前（小さい見出し）を、移った先の名前（大きい見出し）まで動かすときも同じ方法でできる。ただし、撮った画像は箱の幅に合わせて伸び縮みするので、箱が文字より広いと、新旧の文字の大きさがそろわない。見出しに `width: fit-content` を付けて、箱を文字に合わせた。

折り返す位置が前後のページで違うほど長い文字では、途中で新旧の文字が重なって見える。短い時間なので許容した。

画像（`<img>`）は、どちらのページでも同じ URL を使っていて、途中で消えたりちらついたりしなかった。

### ローディング画面を挟むと動かない

移った先が `Suspense` の fallback（`loading.tsx` など）を先に表示すると組ができず、動かない。今回のページには `loading.tsx` がなく、見出しが移動と同じコミットで描かれるため、先読みがなくても動いた。一覧だけを `Suspense` に入れ、見出しを外に出したページでも動いた。

## E2E で確かめる

View Transition の擬似要素のアニメーションでも `animationstart` が `document` に届き、`event.pseudoElement` でどの名前が動いたかがわかる。`startViewTransition` を差し替えずに確かめられる。

```ts
await page.addInitScript(() => {
  const moved: string[] = [];
  Object.assign(window, { movedIcons: moved });
  document.addEventListener("animationstart", (event) => {
    const name = event.pseudoElement.match(
      /^::view-transition-group\((record-icon-.+)\)$/,
    )?.[1];
    if (name) {
      moved.push(name);
    }
  });
});
```

`page.goto` の直後にリンクを押すと、ハイドレーション前で通常のページの読み込みになり、動かないと考えられる（試してはいない）。テストでは、`<Link>` や Server Action の遷移で移ってきたページから押すようにした。

途中の様子を撮る方法は、[Playwright で View Transition のアニメーションを確かめる](../playwright/check-view-transition-animations.md) を参照。
