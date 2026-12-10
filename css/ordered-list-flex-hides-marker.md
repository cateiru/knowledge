# ol の li に display: flex を付けると、番号が出なくなる

2026年12月に、番号付きの一覧（`<ol>` の `list-style: decimal`）で、項目の中の段落と箇条書きの間を空けようとして `li` に `display: flex` を付けたら、番号が消えた。

## 原因

番号（`::marker`）は、`display: list-item` の要素にしか作られない。`li` の既定の `display` は `list-item` だが、`display: flex` に変えると list-item ではなくなり、番号が出なくなる。

```css
/* 番号が出ない */
.clauses {
  list-style: decimal;
}

.clauses > li {
  display: flex;
  flex-direction: column;
  gap: 8px;
}
```

## 対処

`li` は `list-item` のままにし、中の要素どうしの間は margin で空ける。

```css
.clauses {
  padding-left: 24px;
  list-style: decimal;
}

/* flex にすると番号（::marker）が出なくなるため、li の中の要素の間は margin で空ける */
.clauses > li > * + * {
  margin-top: 8px;
}
```

どうしても `li` の中を flex で並べたいときは、`li` の中にもう 1 つ要素を入れて、そちらを flex にする。

## 気づき方

Vitest と Testing Library のテストでは、見出しや文は見つかるので気づけなかった。スクリーンショットを撮って番号がないことに気づいた。見た目の変更は画面で確かめる。
