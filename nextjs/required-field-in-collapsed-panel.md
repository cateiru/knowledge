# 折りたたんだ中の必須の入力欄が空のとき、開いてからフォーカスする

2026年12月に、React 19 と react-aria-components の `Disclosure`・`TextField` で確かめた。

## 困ること

`DisclosurePanel` は、閉じているあいだも中身を DOM に残して `hidden` にする。そのため、中の入力欄の値は閉じたままでもフォームと一緒に送られる。

一方で、中の `required` の入力欄が空だと、ブラウザの検証で送信が止まる。隠れた要素にはフォーカスできないので、利用者からは「ボタンを押しても何も起きない」ように見えるはず (直す前の動きは、仕様から考えたもので、画面では確かめていない)。

次のように、利用者が折りたたみを開かずに空の必須欄を作れる画面で問題になる。

- 折りたたみの外にある「追加する」ボタンで、中の入力欄が増える
- 定型の内容を選ぶと、閉じたまま必須の項目が切り替わる

## 直し方

`invalid` イベントは泡立たないが、捕捉 (capture) の段階では祖先にも届く。パネルの中身を包む要素で受け取り、`flushSync` でその場で開く。

```tsx
const [isExpanded, setIsExpanded] = useState(false);

<Disclosure isExpanded={isExpanded} onExpandedChange={setIsExpanded}>
  {/* 見出しのボタンは省略 */}
  <DisclosurePanel>
    <div onInvalidCapture={() => flushSync(() => setIsExpanded(true))}>
      {children}
    </div>
  </DisclosurePanel>
</Disclosure>;
```

- 祖先の capture は、入力欄自身の `invalid` の処理より先に動く。react-aria は入力欄の側で最初の不正な欄にフォーカスするので、その前に開いておけば、フォーカスは react-aria に任せられる。
- `flushSync` を使うのは、イベントの処理が終わる前に `hidden` を外すため。普通の `setState` だと、フォーカスの時点でまだ隠れていることがある。

## サーバーで見つかったエラーでも開く

範囲の外の値など、サーバーで初めてわかるエラーは `invalid` イベントを起こさない。エラーのオブジェクトを渡し、送信のたびに変わったことを見て開く。

```tsx
const [shownErrors, setShownErrors] = useState(errors);
if (errors !== shownErrors) {
  setShownErrors(errors);
  if (errors) {
    setIsExpanded(true);
  }
}
```

真偽値で渡すと、開いたあとに利用者が閉じて同じエラーをもう一度出したときに変化がなく、開かない。

## 確かめ方

- jsdom では、`form.checkValidity()` を呼んで `aria-expanded` が `true` になることを確かめられる。
- フォーカスが移ることは、実際のブラウザ (Playwright の `toBeFocused()`) で確かめる。

折りたたみの外にも「中の設定が足りない」ことを短く書いておくと、送信する前に気づける。
