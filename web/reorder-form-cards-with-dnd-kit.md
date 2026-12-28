# フォームの中のカードを dnd-kit で並べ替える（React）

入力欄の入ったカードが縦に並ぶフォームで、カードをドラッグ＆ドロップで並べ替えられるようにしたときのメモ。2026年12月に React 19 と `@dnd-kit/react` 0.5.4 で作り、Chromium のマウス・キーボード・タッチの再現で確かめた。iPhone の実機では確かめていない。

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

## 離した直後に保存すると、前の順番のままになる

`onDragEnd` の中の state の更新は、dnd-kit が `startTransition` で包む。画面では並べ替わって見えていても、React が描き直すまでは、ボタンの処理が見ている state も、入力欄の `name`（`items.0.amount` など）も**前の順番**のまま。

3 件の一覧では起きなかったが、57 件の一覧で、離してすぐ「完了」を押すと、8 通りの試し方のうち 3 通りで並べ替えが失われた。

`flushSync` で包むと、その場で描き直せる。

```tsx
onDragEnd={({ canceled, operation: { source } }) => {
  if (!canceled && isSortable(source)) {
    const { initialIndex, index } = source;
    flushSync(() => onMove(initialIndex, index));
  }
}}
```

## 写しの入力欄が、同じ名前でフォームに残る

つかんでいるカードは浮かせて動かすため、元の場所には、カードを複製した写しが置かれる。写しの中の入力欄も `name` を持ったままなので、`new FormData(form)` には**同じ名前の値が 2 つ**入る。写しは、離した後の収まる動きが終わるまで（測ったときは 150ms 後にも）残っていた。ラジオボタンだけは、選択が外れないよう別の名前に変えてある。

`formData.get(name)` は先に見つかったほうを返すため、離した直後に保存すると、別のカードの値を取り違えることがある。送る値は、React の state から入れ直す。

```ts
items.forEach((item, index) => {
  // set は、同じ名前の値をすべて消して 1 つにする
  formData.set(`items.${index}.amount`, item.amount);
});
```

## 送った後のエラーが、別のカードに付く

エラーを `items.1.amount` のように順番で持っていると、エラーが出た後に並べ替えたとき、別のカードにエラーが移る。送ったときのキーの並びを結果と一緒に覚えておき、キーから元の順番を引く。

## カードが 1 つだけのとき

持ち手を出さずに `ref` だけを付けると、読み上げ用のプラグインが、カード全体に `role="button"` や `tabindex="0"` を付ける。並べ替えられないあいだは `ref` も渡さない。

## CSS アニメーションがやり直される

足したカードを広げながら出すような CSS アニメーションは、並べ替えで DOM の要素が置き直されると、最初から再生される。`animationend` で、アニメーション用の属性を外しておく。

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
