# react-aria のダイアログの中で blur() すると、フォーカスが戻って VRT が揺れる

2026年12月に、react-aria-components の `Modal`・`Dialog` と Playwright（Chromium）で確かめた。

## 起きたこと

ダイアログの中の日付の入力欄に `fill()` で値を入れ、フォーカスの枠を消すために `locator.blur()` してから撮った。すると、入力欄のフォーカスの枠が写るかどうかが、実行のたびに変わった。

枠が写らなかった画像でも、日付の月の部分は選択された表示になっていた。つまり、撮ったときには入力欄にフォーカスがあった。

## 原因

`document.activeElement` と `:focus-visible` を、操作のたびに出して確かめた。

```ts
const describe = () =>
  page.evaluate(() => {
    const el = document.activeElement;
    return `${el?.tagName} focus-visible=${el?.matches(":focus-visible")}`;
  });
```

```text
fill のあと: INPUT focus-visible=true
blur の直後: BODY focus-visible=false
100ms 後: INPUT focus-visible=true
```

`blur()` は、フォーカスを body へ移す。react-aria のダイアログ（`FocusScope` の `contain`）は、フォーカスがダイアログの外へ出ると、次のフレームで最後にフォーカスのあった要素へ戻す。そのため、撮るのがフォーカスが戻る前か後かで、見た目が変わる。

枠の色はトランジションで付くため、フォーカスが戻った直後に撮ると、枠がまだ出ていないことがあるとみている（推測）。

## 対処

`blur()` の代わりに、ダイアログそのものにフォーカスを移す。react-aria の `Dialog` は `tabindex="-1"` を持っていて、開いたときもダイアログ自身にフォーカスが当たる。

```ts
const dialog = page.getByRole("dialog", { name: "<ダイアログの名前>" });
const input = dialog.getByLabel("<入力欄のラベル>");
await input.fill("2024-06-20");
await dialog.focus();
await expect(input).not.toBeFocused();
```

フォーカスはダイアログの中にとどまるので、戻されない。100ms 待ってもダイアログにフォーカスがあることを確かめた。直したあとは、5 回撮って 5 回とも同じ画像になった。

ダイアログの外の入力欄（ふつうのページ）には、フォーカスを戻す仕組みがない。そのため `blur()` のままでよいとみている（推測）。同じ VRT の中で、ダイアログの外の入力欄を `blur()` してから撮るケースでは、揺れは出ていなかった。
