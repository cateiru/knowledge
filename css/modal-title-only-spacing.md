# 見出しだけのモーダルで、見出しの下に余白が残る

## 症状

react-aria-components の `Dialog` を使った共通のモーダル部品で、本文を持たず、見出しと右上の閉じるボタン (✕) だけを出すお知らせを作った。`children` に `null` を渡すと、見出しの下の余白が上の余白より大きく見え、枠の中で見出しが上に寄った (2026年12月に確認)。

部品はおおよそ次の作りだった。

```tsx
<Dialog className={styles.dialog}>
  <div className={styles.panel}>
    <div className={styles.header}>
      <Heading slot="title" className={styles.title}>{title}</Heading>
      <IconButton aria-label="閉じる" onPress={onClose} />
    </div>
    <div className={styles.scrollArea}>{children}</div>
  </div>
</Dialog>
```

```css
.panel {
  padding: 24px;
}

/* 見出しと本文のあいだを空ける */
.header {
  margin-bottom: 16px;
}

/* フォーカスの枠が切れないよう、内側に余白を取り、同じだけ外へ広げる */
.scrollArea {
  overflow-y: auto;
  padding: 8px;
  margin: -8px;
}
```

## 原因

見出しと本文のあいだの余白 (`.header` の `margin-bottom`) は、本文があることを前提にしている。本文がないと、この 16px が枠の下の `padding` (24px) に足され、見出しの下だけが 40px になる。

本文の領域 (`.scrollArea`) は、`padding` と負の `margin` が打ち消し合うので、空のときの高さは 0 になる。余白が残った原因は本文の領域ではなく、見出しの `margin-bottom` のほう。

## 対処

`children` を省略できるようにし、省略したときは本文の領域を描かない。そのうえで、見出しが枠の最後の子になったときは下の余白を取らないようにする。

```tsx
type ModalProps = {
  // ...
  /** 見出しと閉じるボタンだけのモーダルでは省略する (見出しの下の余白も取らない) */
  children?: ReactNode;
};

{children != null ? (
  <div className={styles.scrollArea}>{children}</div>
) : null}
```

```css
/* 本文がなく見出しだけのモーダルは、見出しの下の余白を取らない */
.title:last-child,
.header:last-child {
  margin-bottom: 0;
}
```

閉じるボタンを出さないモーダルでは見出しが、出すモーダルでは見出しと閉じるボタンを並べた `.header` が最後の子になるので、両方を指定する。

## 注意すること

- 枠の左上に飾りの要素 (SVG など) を置いている場合も、`children` より前に置いていれば `:last-child` の判定には影響しない。飾りを `children` より後ろに置いている部品では、この方法は使えない。
- `.header` の中の見出しは閉じるボタンが後ろにあるので `:last-child` にならず、見出しどうしの指定がぶつからない。
- Storybook で部品を確かめている場合は、本文のないストーリーを足しておくと、見た目の比較 (VRT) の対象にもなる。
