# 文節で折り返す word-break: auto-phrase は、lang="ja" がないと効かない

日本語の見出しやカードの文を文節で折り返す `word-break: auto-phrase` を付けた部品が、アプリでは文節で折れるのに、Storybook では「カロリ／ーが」のように単語の途中で折れた（2026年12月、Chromium と Storybook 11 で確認）。

## 原因

`auto-phrase` は、文章の言語がわかるときだけ文節を探す。言語は、要素かその祖先の `lang` 属性で決まる。アプリの HTML には `<html lang="ja">` があったが、Storybook が部品を表示するページ（`iframe.html`）には付いていなかった。

効かないときもエラーにはならず、ふつうの折り返し（どの文字の間でも折れる）になるだけなので気づきにくい。

## 直し方

Storybook の `.storybook/preview.tsx` のデコレーターで、アプリと同じ言語を付ける。

```tsx
const withLanguage: Decorator = (Story) => {
  document.documentElement.lang = "ja";
  return <Story />;
};
```

- 部品を単独で表示する場所（Storybook・テスト用のページ・メールのプレビューなど）では、CSS だけでなく `<html>` の属性もアプリとそろえる。
- `lang` を付けると、文字の描き方もごくわずかに変わることがある。300 枚ほどのスクリーンショットのうち 24 枚で、数字を含む部分が画素の単位で変わった。見た目では区別できない差だった。
- `auto-phrase` に対応していないブラウザーでは、ふつうの折り返しになる。文節で折れることを前提にした高さや改行の指定はしない。
