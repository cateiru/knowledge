# 一覧のカードを dnd-kit で並べ替える（React）

一覧を「並べ替えモード」に切り替え、表示しているカードをそのままドラッグ＆ドロップで動かす画面を作ったときのメモ。2026年12月に React 19 と `@dnd-kit/react` 0.5.4 で作り、Chromium のマウス・キーボード・タッチの再現で確かめた。iPhone の実機では確かめていない。

`@dnd-kit/react` は、以前の `@dnd-kit/core`・`@dnd-kit/sortable` を作り直したもので、使い方が違う。0.x なので、版は固定する。

## 基本の形

```tsx
<DragDropProvider
  sensors={SENSORS}
  modifiers={[RestrictToVerticalAxis]}
  plugins={(defaults) => [...defaults, ACCESSIBILITY]}
  onDragEnd={({ canceled, operation: { source } }) => {
    if (!canceled && isSortable(source)) {
      onMove(source.initialIndex, source.index);
    }
  }}
>
  {items.map((item, index) => <Card key={item.id} item={item} index={index} />)}
</DragDropProvider>
```

- カードでは `useSortable({ id, index })` を呼び、`ref` をカードに、`handleRef` を持ち手のボタンに付ける
- ドラッグ中は dnd-kit が DOM の順番を変えて見せる。state は `onDragEnd` で 1 回だけ変えればよい。`initialIndex` と `index` がわかるため、`@dnd-kit/helpers` は要らない
- `RestrictToVerticalAxis` は `@dnd-kit/abstract/modifiers`、`PointerSensor`・`KeyboardSensor`・`Accessibility` は `@dnd-kit/dom` にある。pnpm では、直接 import するなら依存にも書く
- 画面の端での自動スクロールと、Esc での取り消しは、何もしなくても動いた

## 離した直後に保存すると、並べ替えが失われる

`onDragEnd` の中の state の更新は、dnd-kit が `startTransition` で包む。画面では並べ替わって見えていても、React が描き直すまでは、「完了」ボタンの処理が見ている state は**前の順番**のまま。

「順番が変わっていなければ送らずに終える」と書いていたため、離してすぐ「完了」を押すと、並べ替えが黙って捨てられた。3 件の一覧では起きず、57 件では 8 通りの試し方のうち 3 通りで起きた。

最新の順番を ref にも持ち、保存するときはそちらを読む。

```tsx
const latest = useRef(items);

const reorder = (update: (current: Item[]) => Item[]) => {
  latest.current = update(latest.current);
  setItems(latest.current);
};
```

単体テストでは、並べ替えの部品を「`startTransition` の中で `onChange` を呼ぶボタン」に置き換え、1 つの `act` の中で続けて「完了」を押すと再現できる。

```tsx
await act(async () => {
  move.click();
  finish.click();
});
```

## タッチで長押しを待たせない

既定の `PointerSensor` は、マウスで持ち手をつかむとすぐ動くが、タッチでは 250ms の長押しを待つ。スクロールと区別するためなので、持ち手だけでつかむなら要らない。

```ts
PointerSensor.configure({ activationConstraints: () => undefined })
```

持ち手には `touch-action: none` を付ける。持ち手の外を触ったときは、これまでどおりスクロールできる。

## つかんで動かすほかに、ボタンも置く

- 持ち手の上下に ▲▼ を置き、1 つずつ動かせるようにした。ドラッグが難しい人のための手段は [WCAG 2.5.7](https://www.w3.org/TR/WCAG22/#dragging-movements) でも求められている。続けて押すためのフォーカスの扱いは [一覧の並べ替えを「上へ」「下へ」のボタンで作る](reorder-list-with-buttons.md) と同じ
- `useSortable` に `transition: { idle: true }` を渡すと、ドラッグしていないときに `index` が変わっても、同じ動きで入れ替わる。`prefers-reduced-motion` のときは動かない

## 読み上げを日本語にする

既定の説明と通知は英語。`Accessibility.configure` で差し替える。

- `screenReaderInstructions.draggable`：持ち手の説明
- `announcements`：`dragstart`・`dragover`・`dragend` の文章を返す関数。名前は `useSortable` の `data` で渡し、`operation.source.data` から読む
- 持ち手の `aria-roledescription` は、付けておけば上書きされない

## jsdom でのテスト

- 要素の位置がないため、つかんで動かすところは確かめられない。Playwright で、マウスを少しずつ動かして（`steps`）確かめる
- `getAnimations` がなく、`index` が変わると例外になる。`document` と `Element.prototype` に、空の配列を返すものを足す
