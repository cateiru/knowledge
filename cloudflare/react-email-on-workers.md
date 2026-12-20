# React Email のテンプレートを Workers で HTML にして、Email Service で送る

テキストだけで送っていたお知らせのメールを、React Email で作った HTML でも送るようにしたときのメモ（2026年12月）。送信は Cloudflare Workers の Workflow から Email Service の `send_email` バインディングで行い、アプリは Next.js（OpenNext）。送る仕組み自体は [Workers の定期実行から、お知らせのメールを二重に送らずに送る](workers-send-email-digest.md) を参照。

確かめたのは、単体テスト、`wrangler dev`（workerd）の上で HTML を作れること、試しの Worker の `wrangler deploy --dry-run` でのバンドルの大きさ、Playwright でのスクリーンショット（[メールの HTML を Playwright の VRT で撮る](../vrt/email-html-vrt.md)）まで。**実際のメールアプリでの表示は、書いた時点ではまだ確かめていない。**

## 構成

- テンプレートはモノレポの別のパッケージ（`packages/<email>`）に置き、`render<Name>Email(props): string` のような、HTML の文字列を返す関数だけを公開した。
  - ビルドは要らない。TypeScript のままアプリから import し、アプリのバンドラー（wrangler・Next.js）がまとめる。
  - パッケージには Next.js・DB などを import させない（Biome の `noRestrictedImports` で止めた）。
- テキストの本文は、今までどおりアプリの側で作る。HTML とテキストの文言は、両方を直す決まりにした。
- Email Service の `send()` に `text` と `html` の両方を渡すと、両方を含むメールになる。HTML を表示しないメールアプリでは、テキストが表示される。

```ts
await env.EMAIL.send({
  to,
  from,
  subject,
  text,
  ...(html === null ? {} : { html }),
});
```

- HTML を作るところで例外が出たら、エラーのログを残して `html` を付けずに送るようにした。お知らせが届かないより、テキストだけで届くほうがよいと判断した。

## React Email のパッケージ

2026年12月の時点（React Email 6 系）では、コンポーネントと `render` が `react-email` パッケージにまとまっている。

```sh
pnpm add react-email --filter <email-package>
```

- 個別の `@react-email/components`・`@react-email/html` などは、npm で deprecated になっていた（`npm view @react-email/components deprecated` で確かめた）。
- プレビューのサーバー（`email dev`）は、Next.js を含む `@react-email/ui` が別に要る。今回は使わず、見た目は VRT で確かめることにした。

## `render` を使わずに、`renderToStaticMarkup` で HTML にする

React Email の `render` は、整形（`pretty`）のための Prettier と、テキストにするための html-to-text を読み込む。試しの Worker でバンドルの大きさを比べると、次のようになった。

| 作り方 | `wrangler deploy --dry-run` の大きさ |
| --- | --- |
| `render` を使う | gzip で約 340KiB（Prettier を含む） |
| コンポーネントと `react-dom/server` だけ | 628KiB、gzip で約 111KiB |

メールは送るだけで整形は要らず、テキストは別に作っているので、`react-dom/server` の `renderToStaticMarkup` で HTML にし、`render` と同じ後始末だけを自分で書いた。

```ts
import type { ReactElement } from "react";
import { renderToStaticMarkup } from "react-dom/server";

// 多くのメールアプリが前提にしている XHTML 1.0 Transitional の DOCTYPE（render と同じもの）
const DOCTYPE =
  '<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">';

// React 19 が <img> を描くときに足す画像の先読み。メールでは意味がない
const IMAGE_PRELOAD_LINK = /<link\b[^>]*\brel="preload"[^>]*\bas="image"[^>]*\/?>/g;

export function renderEmail(element: ReactElement): string {
  const html = renderToStaticMarkup(element).replace(IMAGE_PRELOAD_LINK, "");
  return `${DOCTYPE}${html}`;
}
```

- `renderToStaticMarkup` は DOCTYPE を付けないので、自分で前に付ける。
- React 19 は、`<img>` を含むと `<link rel="preload" as="image" ...>` を出力に足す。テストで出力を見て気づいた。メールでは不要なので消した。
- wrangler でバンドルすると、`react-dom/server` は workerd 向けの条件で `react-dom/server.edge` が選ばれた。`wrangler dev` の上で、Workflow から HTML を作れることを確かめた。

## Next.js の画面から import されるモジュールとは分ける

Next.js の App Router では、Server Component の依存から `react-dom/server` を import できない（Next.js の決まり）。メールを送るモジュールには、設定の画面（Server Component）から使う関数（メールの設定を読むもの）も入っていたため、HTML を作る関数は別のモジュールに分け、Workflow の送信の処理からだけ import するようにした。

- 分けた状態で `next build` が通ることは確かめた。分けずにエラーになるかどうかは試していない。

## テンプレートを書くときの注意

- 画像・リンクは絶対 URL にする。ロゴはアプリのオリジンの PNG を使った（Gmail などは SVG を表示しないため）。
- 受信一覧に出る短い文（`<Preview>`）は 1 行で出るので、本文の改行は空白に置き換えてから渡した。
- 本文の改行は `\n` で分けて `<br />` でつないだ。HTML のエスケープは React に任せられる（テストで `<script>` が `&lt;script&gt;` になることを確かめた）。
- メールアプリのダークモードで色が勝手に反転されないよう、`<meta name="color-scheme" content="light">` と `<meta name="supported-color-schemes" content="light">` を入れた。効くのは対応しているアプリだけ（推測を含む。実機では確かめていない）。
- スタイルは React Email のコンポーネントの `style` にインラインで書いた。CSS のクラスや `<style>` は、メールアプリによって消される（一般に言われていること）。
