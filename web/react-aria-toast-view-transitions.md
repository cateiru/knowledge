# React Aria の Toast に、出るとき・消えるときのアニメーションを付ける

react-aria-components の Toast（`UNSTABLE_Toast`・`UNSTABLE_ToastRegion`・`UNSTABLE_ToastQueue`）に、「下からすばやく滑り込んで現れ、ふわっとフェードアウトして消える」動きを付けた。2026年12月に react-aria-components 1.22 と React 19.3 で試した。

## なぜ View Transitions を使うのか

Toast は、閉じたり時間切れになったりした時点で、キューからも DOM からもすぐに外れる。CSS のアニメーションだけでは、消えるときの動きを見せられない。

react-aria の `ToastQueue` には、表示の切り替え（購読者への通知）を包む `wrapUpdate` オプションがある。ここで `document.startViewTransition` を使うと、消えたトーストも切り替える前の画像（`::view-transition-old`）としてフェードアウトさせられる。並んでいるほかのトーストも、`::view-transition-group` で新しい位置へ滑らせられる。

`ToastQueue` の `close` を上書きして消えるのを遅らせる方法も考えたが、残ったトーストが一瞬で詰まるのを別に動かす必要があり、手間が大きいのでやめた。

## キューの wrapUpdate

```tsx
import { UNSTABLE_ToastQueue as ToastQueue } from "react-aria-components";
import { flushSync } from "react-dom";

function canAnimateToast(): boolean {
  if (typeof document === "undefined" || typeof document.startViewTransition !== "function") {
    return false;
  }
  // 種類（types）を付けられない古いブラウザでは、ページ全体がクロスフェードし、操作も受け付けなくなるため動かさない
  if (typeof ViewTransition === "undefined" || !("types" in ViewTransition.prototype)) {
    return false;
  }
  // ほかの View Transition の途中で始めると、そちらが打ち切られる
  const { activeViewTransition } = document as { activeViewTransition?: ViewTransition | null };
  if (activeViewTransition) {
    return false;
  }
  return !(window.matchMedia?.("(prefers-reduced-motion: reduce)").matches ?? false);
}

function wrapToastUpdate(update: () => void) {
  if (!canAnimateToast()) {
    update();
    return;
  }
  try {
    document.startViewTransition({
      // 切り替えたあとの見た目を撮れるよう、React の描画をこの中で終わらせる
      update: () => flushSync(update),
      types: ["toast"],
    });
  } catch {
    update();
  }
}

export const toastQueue = new ToastQueue<Content>({
  maxVisibleToasts: 5,
  wrapUpdate: wrapToastUpdate,
});
```

- `flushSync` を使うのは、`startViewTransition` の `update` が終わった時点の DOM が「切り替えたあと」として撮られるため。通知だけして React の描画が後回しになると、動きが付かない。
- `startViewTransition` に `{ update, types }` のオブジェクトを渡せない古いブラウザでは、引数が関数でないため例外になると考えられる（仕様の引数の型からの推測で、古いブラウザでは試していない）。`ViewTransition.prototype` に `types` があるかで見分け、念のため `try` でも囲んだ。
- TypeScript の DOM の型（5.9 時点）には `document.activeViewTransition` が無いので、型を付けて読む。

## トーストに名前を付ける

トーストごとに別の `view-transition-name` を付け、共通の `view-transition-class` でまとめて CSS を当てる。react-aria のトーストの `key`（`_` で始まる英数字）は、そのまま名前に使える。

```tsx
<AriaToast
  toast={toast}
  style={{ viewTransitionName: toast.key, viewTransitionClass: "app-toast" }}
>
```

CSS Modules の中に `view-transition-class` を書いたときに値がそのまま残るかは確かめておらず、確実なインラインの style にした。

## 動きの CSS

`::view-transition-*` はクラスを含まないセレクターなので、CSS Modules（pure モード）には書けない。グローバルな CSS に置き、Toast のコンポーネントから `import "./toastTransition.css";` で読み込んだ。Next.js（Turbopack）の App Router でも、共有パッケージの中のコンポーネントからのグローバル CSS の import がそのまま取り込まれることを確かめた。

```css
/* トーストの出し入れのあいだも、ページは止めずにそのまま見せ、リンクやボタンも押せるようにする */
:root:active-view-transition-type(toast)::view-transition-old(root) {
  display: none;
}

:root:active-view-transition-type(toast)::view-transition-new(root) {
  animation: none;
}

:root:active-view-transition-type(toast)::view-transition {
  pointer-events: none;
}

/* 並んでいるほかのトーストは、出てくるトーストと同じ速さで新しい位置へ動かす */
::view-transition-group(.app-toast) {
  animation-duration: 300ms;
  animation-timing-function: cubic-bezier(0.16, 1, 0.3, 1);
}

/* 出るとき：画面の下の外から、すばやく滑り込ませる */
::view-transition-new(.app-toast):only-child {
  animation: 300ms cubic-bezier(0.16, 1, 0.3, 1) both app-toast-enter;
}

/* 消えるとき：その場でふわっとフェードアウトさせる */
::view-transition-old(.app-toast):only-child {
  animation: 400ms ease-out both app-toast-exit;
}

@keyframes app-toast-enter {
  from {
    /* トーストの高さ＋画面の下端からの余白＋影の広がりの分だけ下げ、画面の外から出す */
    translate: 0 calc(100% + 32px);
  }
}

@keyframes app-toast-exit {
  to {
    opacity: 0;
  }
}
```

- 何もしないと、切り替えのあいだ（ここでは最大 400ms）はページ全体が「切り替える前の画像」と重なってクロスフェードし、`::view-transition` がクリックを受け止める。トーストを出した直後に別のボタンを押すと、押せないことになる。種類 `toast` のあいだだけ、root の古い画像を消し、新しい画像（生きている表示）を動かさず、`pointer-events: none` にした。
- `:only-child` は、出るとき（新しい画像だけ）と消えるとき（古い画像だけ）を見分けるため。位置が変わるだけのトーストには既定のクロスフェードが残るが、中身が同じなので見た目は変わらない。

## 新しいトーストを下端に並べる

`ToastQueue` は、新しいトーストを配列の先頭に入れる。画面の右下に縦に並べる場合、`flex-direction: column` のままだと新しいものが上に並び、下から滑り込むときに前からあるトーストの上を通ってしまう。`column-reverse` にして新しいものを画面の下端に置き、前からあるものを `::view-transition-group` で上へ押し上げるようにした。

```css
.region {
  position: fixed;
  right: 16px;
  bottom: 16px;
  display: flex;
  flex-direction: column-reverse;
  gap: 8px;
}
```

`ToastRegion` の中の `ol`・`li` は `display: contents` なので、トーストの要素がそのまま flex の子になる。

## テスト

jsdom には `document.startViewTransition` も `ViewTransition` も無いので、何もしなければ今までどおりすぐに切り替わり、既存のテストはそのまま通る。動かす場合の分岐は、Vitest で次のように差し替えて確かめた。

```ts
vi.stubGlobal("ViewTransition", class { get types() { return new Set<string>(); } });
const startViewTransition = vi.fn((options: StartViewTransitionOptions) => {
  options.update?.();
  return {} as ViewTransition;
});
Object.defineProperty(document, "startViewTransition", { configurable: true, value: startViewTransition });
Object.defineProperty(window, "matchMedia", { configurable: true, value: vi.fn(() => ({ matches: false })) });
```

- `toHaveBeenCalledWith(expect.objectContaining({ types: ["toast"] }))` で、種類を付けて呼んだことを確かめる。
- `matches: true`（視差効果を減らす）、`document.activeViewTransition` がある、`ViewTransition` に `types` が無い、の 3 つで呼ばれないことを確かめる。
- 後片付けで `vi.unstubAllGlobals()` と、`defineProperty` で足したプロパティの `delete` をする。
- jsdom の style が `view-transition-name` を扱えるかは確かめておらず、名前が付いたかはテストしていない（ブラウザで確かめた）。

ブラウザでの動きの確かめ方は、[Playwright で View Transition のアニメーションを確かめる](../playwright/check-view-transition-animations.md) を参照。
