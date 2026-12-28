# 静的なサイトに Cloudflare Web Analytics のビーコンを手で埋め込む

同じゾーンにアクセス解析を使わないアプリがあるため、ゾーンの自動の差し込みは使わず、Astro で作った紹介ページにだけビーコンを埋め込んだときのメモ（2026年12月）。ビーコンの版の表記は `2026.10.1`。

送る情報は [Cloudflare Web Analytics が送る情報を確かめる](web-analytics-sent-data.md) にまとめている。

## 埋め込むタグ

```html
<script
  type="module"
  src="https://static.cloudflareinsights.com/beacon.min.js"
  data-cf-beacon='{"token": "<サイトのトークン>", "spa": false}'
></script>
```

`</body>` の前に、1 ページに 1 つだけ置く。スクリプトの版を固定できないため、`integrity`（SRI）は付けられない（[公式の FAQ](https://developers.cloudflare.com/web-analytics/faq/)）。

## ページ内リンクが、別のページの表示として数えられる

ビーコンは既定で SPA の移動を数える。Navigation API の `navigate` イベントを聞いていて、`#features` のようなページ内リンクの移動も対象になる。

実際に Chromium で動かして比べた。

| 設定 | ページ内リンクを 1 回押したとき |
| --- | --- |
| 既定 | ページの表示として送信される |
| `"spa": false` | 送信されない |

移動のたびに HTML を読み込み直すサイトなら、`"spa": false` を付ける。送る URL からはハッシュが除かれるため、集計を見ても、同じページの表示が増えただけに見えて気づきにくい。

## Content-Security-Policy

```text
script-src https://static.cloudflareinsights.com/beacon.min.js; connect-src https://cloudflareinsights.com
```

- 送り先は、手で埋め込むと `cloudflareinsights.com`、自動の差し込みだと自分のドメインになる。`connect-src` の書き方が変わる
- ほかに自分のサイトから通信しないなら、`connect-src` に `'self'` は要らない

## 本番のビルドにだけ埋め込む

トークンは HTML に出るので秘密ではない。それでもコードに直接書かず、ビルドのときの環境変数で渡し、ないときはタグごと出さないようにした。開発・テスト・スクリーンショットの比較・プレビューから送られず、リポジトリを複製した人のサイトにも入らない。

Astro では `astro.config.ts` の `env.schema` に書くと、長さも確かめられる。

```ts
env: {
  schema: {
    WEB_ANALYTICS_TOKEN: envField.string({
      context: "server",
      access: "public",
      optional: true,
      length: 32,
    }),
  },
},
```

- `.astro` では `import { WEB_ANALYTICS_TOKEN } from "astro:env/server"` で読む。`<script>` には `is:inline` を付け、Astro に加工させない
- Workers Builds のビルド変数をダッシュボードで入れると、プレビューのビルドにも同じ値が入っていた。プレビューのスクリプトを `env -u WEB_ANALYTICS_TOKEN astro build && ...` にして外した
- 変数を入れ忘れてもビルドは成功し、解析だけが動かない。公開したあとに、ブラウザーの開発者ツールで送信を確かめる

## 外に送らずに動きを確かめる

本物のビーコンを読み込ませ、送信だけを Playwright で止めると、集計を汚さずに確かめられる。CSP で止められた通信は `page.route` に届かないため、CSP の確認にもなる。

```ts
await page.route("https://cloudflareinsights.com/**", async (route) => {
  if (route.request().method() === "POST") {
    sent.push(route.request().postDataJSON());
  }
  await route.fulfill({
    status: 204,
    headers: {
      "access-control-allow-origin": "<ページのオリジン>",
      "access-control-allow-headers": "content-type",
    },
  });
});
```

`_headers` の CSP も効かせるため、`astro preview` ではなく `wrangler dev` で配信した。

## OpenTofu でサイトを作る

Cloudflare のプロバイダ（5.29.0）の `cloudflare_web_analytics_site` に、`host` と `auto_install = false` を渡し、`site_token` を出力する。API トークンには Account Settings の Edit が要る。`tofu validate` までは通したが、apply はまだしていない。ゾーンがすでに Web Analytics に登録されているとき、その中のホスト名を別のサイトとして作れるかも、まだ確かめていない。
