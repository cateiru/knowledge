# Astro の静的出力を、コードを持たない Worker で配信する

紹介ページ（LP）を、既存のアプリとは別の Cloudflare Workers として、Astro の静的出力（SSG）で作ったときのメモ（2026年12月）。
Astro 7.4・@astrojs/react 7.1・wrangler 4.171・Vitest 5・Biome 2.6 で確かめた。

## 構成

- Astro の静的出力で HTML を書き出し、Worker のコード（`main`）を持たない、静的アセットだけの Worker で配信する。
- ページの中身は React のコンポーネント（CSS Modules）で書き、ほかのアプリと共通の UI 部品をそのまま使う。
- `client:*` のディレクティブを付けなければ、React のコンポーネントはビルド時に HTML になるだけで、ページは JavaScript を読み込まない。
  ただし、どこからも参照されない `client.*.js` は `dist/_astro/` に書き出される（読み込まれないので実害はない）。

Next.js の静的出力（`output: "export"`）も考えたが、App Router は React と Next のランタイムの JavaScript を必ず出すため、JavaScript を出さずに React の部品を使える Astro にした。

## wrangler の設定

```jsonc
{
  "name": "<worker-name>",
  "compatibility_date": "<date>",
  "assets": {
    "directory": "./dist",
    // /foo/ で dist/foo/index.html を返し、/foo/index.html・/foo は /foo/ へリダイレクトする
    // （Astro の既定の build.format: "directory" に合わせる）
    "html_handling": "auto-trailing-slash",
    // 静的アセットにないパスは dist/404.html を 404 で返す
    "not_found_handling": "404-page"
  },
  "routes": [{ "pattern": "<host>", "custom_domain": true }],
  "workers_dev": false,
  "preview_urls": true,
  // wrangler preview（Worker Previews）は、このブロックがないと失敗する。バインディングがなければ空でよい
  "previews": {}
}
```

`wrangler dev` で配信して、次を確かめた。

- `/` は 200、`/index.html` は `/` へ 307、知らないパスは `404.html` の中身を 404 で返す。
- `public/_headers`（`dist/_headers` に書き出される）のヘッダーがすべての応答に付く。`/_headers` そのものは配信されない。

`previews` ブロックについては [Worker Previews のメモ](worker-previews.md) も参照。

## CSP でスクリプトとインラインのスタイルを禁止する

JavaScript を読み込まないので、`_headers` で次のように厳しくした。

```text
/*
  Content-Security-Policy: default-src 'self'; script-src 'none'; object-src 'none'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'
  X-Content-Type-Options: nosniff

/_astro/*
  Cache-Control: public, max-age=31536000, immutable
```

`default-src 'self'` は `style-src` にも効くため、Astro の既定のままだと次の 2 つが CSP に止められる。`astro.config.ts` で両方とも止めた。

- 小さい CSS を `<style>` で HTML に埋め込む → `build.inlineStylesheets: "never"`
- 小さい画像を data: の URL にする → `vite.build.assetsInlineLimit: 0`

構造化データ（JSON-LD）の `<script type="application/ld+json">` は実行されないので、`script-src 'none'` でも問題ない。

### ゾーンの Web Analytics のビーコンが CSP に止められる

ゾーンで Cloudflare Web Analytics の自動の差し込みが有効になっていると、同じゾーンの新しいホスト名で
公開したこの LP にも、エッジでビーコン（`static.cloudflareinsights.com/beacon.min.js`）の `<script>` が
差し込まれた。`script-src 'none'` で止められ、ブラウザのコンソールに CSP 違反のエラーが出る（2026年12月に確認）。

- `curl` で取った HTML には差し込まれていなかった。`User-Agent` をブラウザのものにし、`Accept: text/html` を
  付けると差し込まれた。公開後の確認は、ブラウザ（Playwright など）のコンソールも見る。
- 解析が要るなら CSP でビーコンを許可する（スクリプトの読み込みと送信先の両方）。要らないなら、Web Analytics の
  設定でそのホスト名を差し込みの対象から外す。どちらにするかは、プライバシーポリシーとの兼ね合いで決める。

CSP を持たないほかのページ（同じゾーンのアプリ本体など）では、ビーコンが実際に送られている（`POST /cdn-cgi/rum` が 204）。
プライバシーポリシーに「アクセス解析を使っていない」と書いているなら食い違うので、ゾーンの設定も確かめる。
止めるときは、`cf` でサイトを無効にした。PUT なので、変えない項目（`lite` など）も指定しないと既定値に戻るおそれがある。
反映には 30 秒ほどかかった。

```sh
cf rum site-info list   # サイトの site_tag と、ruleset の enabled・lite を確かめる
cf rum site-info update <site_tag> --auto-install true --enabled false --lite <今の値> --zone-tag <ゾーンの ID> --dry-run
cf rum site-info update <site_tag> --auto-install true --enabled false --lite <今の値> --zone-tag <ゾーンの ID>
```

Cloudflare のドキュメントによると、手でビーコンを埋め込んだときの送り先は `cloudflareinsights.com` になる
（自動の差し込みのときは同じドメイン）。一部のページだけで使うなら、ゾーンの自動の差し込みは無効のままにして、
そのページに手で埋め込むほうが、ほかのページに入る心配がない。

### SVG の属性は、インラインのスタイルの禁止にかからない

アプリと共通の React の部品で、SVG のイラスト（`fill="#…"` の塗りと、`clip-path="url(#<id>)"` の切り抜き）を
LP にも出した（2026年12月）。`fill`・`clip-path` は SVG のプレゼンテーション属性で、`style` 属性ではないため、
`style-src` を `'self'` に絞った CSP でも止められない。書き出した HTML に `style` 属性がないことも確かめた。

## React の useId で作る ID は、静的出力でもページの中で重ならない

SVG の `clipPath` の ID を React の `useId` で作る部品を、`client:*` なしで LP に出した（2026年12月、
Astro 7.4・@astrojs/react 7.1・React 19.3）。Astro はページの中の React の部品を 1 つずつ別に描くので、
部品ごとに `useId` の数え方が最初からになり、別の部品と ID が重ならないかを確かめた。

- @astrojs/react のレンダラー（`@astrojs/react-renderer` の `dist/server.js` の `renderToStaticMarkup`）は、
  描くたびにページの中で数を増やした接頭辞を作り、React の `identifierPrefix` として渡している。
- そのため、ヘッダー・フッターなどの別の部品と同じページに並べても、ID は重ならない。実際に書き出した HTML では
  `id="_r4R_1_"` のように、描画ごとの接頭辞（ここでは `r4`）が入っていた。
- 1 つの部品の中で `useId` を何回呼んでも、React の通常のとおり別の ID になる。

ID が重なると、`url(#<id>)` はページの中で先に出てきた同じ ID の要素を指すため、別の部品の切り抜きを
使ってしまうおそれがある（今回は重ならなかったので、実際には試していない）。ページを書き出したら、
`id="…"` に重なりがないことを確かめるとよい。

```sh
grep -o 'id="[^"]*"' dist/<page>.html | sort | uniq -d   # 何も出なければ重なりはない
```

## アカウント全体の Access と、新しい Worker のカスタムドメイン

Workers & Pages の「Protect all Workers」を **All traffic** にしていると、既存・新規の Worker の本番の URL とプレビューの URL のどちらにも、Worker が動く前に Access がかかる。
誰でも見られるページを公開するには、その Worker に Worker 単位の Access を作り、対象をプレビューだけ（Previews only）にして、本番のカスタムドメインを Access の対象から外す。

OpenTofu（Cloudflare プロバイダ 5 系）では、`destinations` を `preview_worker` にしたアプリケーションで表せる。

```hcl
resource "cloudflare_zero_trust_access_application" "<name>_preview" {
  account_id = var.account_id
  name       = "<worker-name> (preview)"
  type       = "self_hosted"
  destinations = [
    { type = "preview_worker", worker_id = local.<name>_worker.id },
  ]
  policies = [
    { id = var.<policy>_id, precedence = 1 },
  ]
}
```

`worker_id` は、`data "cloudflare_workers"` の一覧から名前で引いている。そのため、Worker をまだ作っていないと plan が失敗する。
Workers Builds で Worker を作る → apply → カスタムドメインを足した変更をデプロイ、の順にする。

この順番だと、先にデプロイしてしまっても、Worker 単位の Access ができるまでは全体の Access で守られたまま（誰も開けないだけ）で、公開前の中身が見えることはない、と考えている。
このメモを書いた時点では、apply と公開はまだしていない（確かめていない）。

## Vitest からビルドして HTML を確かめる

`astro` の `build()` を Vitest から呼び、書き出した HTML の SEO のタグや、JavaScript を読み込んでいないことを確かめた。

```ts
import { mkdtempSync } from "node:fs";
import path from "node:path";
import { build } from "astro";

const outDir = mkdtempSync(path.join(ROOT, "node_modules/.cache", "build-test-"));
await build({ root: ROOT, outDir, logLevel: "error" });
```

`outDir` を `os.tmpdir()`（`/tmp`）の下にすると、`EXDEV: cross-device link not permitted` で失敗した。
Astro がビルドの途中のファイルを `rename` で動かしていて、`/tmp` が別のファイルシステム（tmpfs）だと `rename` できないため。
プロジェクトと同じファイルシステムの `node_modules/.cache` の下にした。

## Biome が `.astro` の import を「使っていない」と誤検知する

Biome 2.6 は `.astro` の先頭のスクリプト（frontmatter）しか見ず、テンプレートの中で使っている import や変数を `noUnusedImports`・`noUnusedVariables` で「使っていない」と判定する。
`.astro` はレイアウトとページの薄い入れ物だけにして、`biome.json` の `overrides` で `.astro` だけこの 2 つを外した。

```json
{
  "overrides": [
    {
      "includes": ["<path>/**/*.astro"],
      "linter": {
        "rules": {
          "correctness": {
            "noUnusedImports": "off",
            "noUnusedVariables": "off"
          }
        }
      }
    }
  ]
}
```

`biome.json` は JSONC ではないので、理由をコメントで書こうとすると読み込みに失敗する（`biome.jsonc` にすればコメントを書ける）。

## `astro preview` を Playwright の webServer で起動する

Astro 7 の `astro preview` は、ロックファイルで「ほかの preview が動いているか」を見ていて、動いていると次のように出して、起動せずにすぐ終わる。

```text
Preview server already running at http://localhost:<port> (pid <pid>)
  Stop:   astro preview stop
  Status: astro preview status
  Logs:   astro preview logs
```

Playwright の `webServer` で起動していると、前の実行で残った preview があったときに `Process from config.webServer exited early.` で失敗した。
残ったプロセスを止めると動いた。ロックを見ないで起動する `--ignore-lock` を付けておいた（残ったプロセスがある状態で `--ignore-lock` が効くかまでは確かめていない）。

```ts
webServer: {
  command: `pnpm --filter <pkg> exec astro preview --port ${PORT} --ignore-lock`,
  url: `http://localhost:${PORT}`,
  reuseExistingServer: !process.env.CI,
},
```

`astro preview --help` には、ほかに `--background`（裏で起動する）と、`stop`・`status`・`logs` のサブコマンドがある。
