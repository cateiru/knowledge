# ログインが必要なアプリで、一部のページだけをクローラーに読ませる

ほとんどのページにログインが必要な Next.js（App Router）のアプリで、ヘルプ・利用規約・プライバシーポリシーだけを検索エンジン・AI のクローラーに読ませ、ほかのページ（ログイン画面を含む）は読ませないようにしたときのメモ（2026年12月）。

## 先に確かめること：robots.txt がログイン画面へリダイレクトされていないか

middleware で「ログインしていなければ `/login` へリダイレクト」としていると、`/robots.txt` もリダイレクトされる。

```sh
curl -sS -o /dev/null -w "%{http_code} %{redirect_url}\n" https://<host>/robots.txt
```

実際に、本番で `307 https://<host>/login?callbackUrl=%2Frobots.txt` が返っていた。

クローラーはリダイレクトをたどってログイン画面の HTML を robots.txt として読む。HTML には robots.txt の有効な行がないため、規則がない（すべて許可）のと同じになる（Google のドキュメントの仕様。今回のクローラーの挙動そのものは確かめていない）。

そのため、`/robots.txt` と `/sitemap.xml` は middleware でログインを確かめないパスに加える。

```ts
const PUBLIC_PATH_PREFIXES = [
  "/login",
  "/robots.txt",
  "/sitemap.xml",
  // ...
];
```

## robots.ts

`src/app/robots.ts` を置くと `/robots.txt` を返せる。

```ts
import type { MetadataRoute } from "next";

export default async function robots(): Promise<MetadataRoute.Robots> {
  return {
    rules: {
      userAgent: "*",
      allow: [
        "/help",
        "/terms",
        "/privacy",
        "/sitemap.xml",
        "/_next/static/",
        "/images/help/",
        "/opengraph-image",
      ],
      disallow: "/",
    },
    sitemap: `${await requestOrigin()}/sitemap.xml`,
  };
}
```

書き出された内容（dev サーバーで確かめた）。

```text
User-Agent: *
Allow: /help
Allow: /terms
Allow: /privacy
Allow: /sitemap.xml
Allow: /_next/static/
Allow: /images/help/
Allow: /opengraph-image
Disallow: /

Sitemap: http://localhost:3000/sitemap.xml
```

注意する点は次のとおり。

- Next.js は 1 つの規則の中で `Allow` を `Disallow` より先に書き出す。Google・Bing は一致した行のうち最も長いものを使う（RFC 9309）ので順番は関係ないが、先に一致した行を使う古いクローラーでも `Allow` が効くよう、この順のままにする。
- ページだけを許可すると、Google はページの描画に使う JavaScript・CSS・フォント（`/_next/static/`）を読めず、描画が崩れたものとして扱うことがある。ページで使う画像も許可する。
- 共有したときのカードの画像（`/opengraph-image`）も許可する。X のクローラーは robots.txt に従うため、禁止すると画像のないカードになる。
- `Allow: /help` は前方一致なので `/helpxxx` にも一致する。そのようなページがなければ気にしなくてよい（`$` で終わりを指定する書き方は、対応していないクローラーがある）。
- robots.txt は「読まない」の指示で、「検索結果に出さない」の指示ではない。外からリンクされたページは、中身なしで URL だけが出ることがある。ログインが必要なページはどのみちログイン画面へ飛ぶので、今回は `noindex` までは付けなかった。

## sitemap.ts

`src/app/sitemap.ts` を置くと `/sitemap.xml` を返せる。ヘルプの記事の一覧をコードで持っているなら、そこから作ると記事を足したときに直し忘れない。

```ts
export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const origin = await requestOrigin();
  return ["/help", ...topics.map((t) => `/help/${t.slug}`), "/terms", "/privacy"].map(
    (path) => ({ url: `${origin}${path}` }),
  );
}
```

sitemap.xml の URL は、sitemap.xml と同じホストの絶対 URL にする。固定の公開 URL を持たないアプリでは、`next/headers` の `headers()` の `x-forwarded-host`・`host` から組み立てる（`requestOrigin()`）。`headers()` を使うと、robots.ts・sitemap.ts はリクエストごとに作られる。

## テスト

robots.ts の返り値を、RFC 9309 の決め方（一致した行のうち最も長いものを使い、同じ長さなら Allow）で評価して、パスごとに読めるかを確かめる。sitemap.xml に載せたページがすべて許可されているかも、同じ関数で確かめられる。

```ts
async function isAllowed(pathname: string) {
  const { rules } = await robots();
  const rule = Array.isArray(rules) ? rules[0] : rules;
  const toArray = (v?: string | string[]) => (v === undefined ? [] : [v].flat());
  const matches = [
    ...toArray(rule.allow).map((path) => ({ path, allow: true })),
    ...toArray(rule.disallow).map((path) => ({ path, allow: false })),
  ].filter(({ path }) => pathname.startsWith(path));
  if (matches.length === 0) return true;
  matches.sort(
    (a, b) => b.path.length - a.path.length || Number(b.allow) - Number(a.allow),
  );
  return matches[0].allow;
}
```

`headers()` を使うので、Vitest では `vi.mock("next/headers", ...)` でホストを渡す。

ログインなしで取れることは、Playwright の `request` でリダイレクトをたどらずに確かめる。

```ts
const response = await request.get("/robots.txt", { maxRedirects: 0 });
expect(response.status()).toBe(200);
```

## Cloudflare Access で守っているホスト

管理画面のように Cloudflare Access で守っているホストは、`/robots.txt` も Access のログイン画面（`*.cloudflareaccess.com`）へ 302 でリダイレクトされる（curl で確かめた）。Worker に robots.txt を置いても Access の手前で止まって読まれないので、置いても意味がない。中身はクローラーから見えないので、そのままでよいと判断した。`Disallow: /` を読ませたいなら、Access に robots.txt のパスだけを通す（Bypass の）アプリケーションを足す必要がある。

## Cloudflare のゾーンで AI のクローラーを止めていないか

AI のクローラーにも読ませたいときは、ゾーンのボット対策で AI のクローラーをブロックしていないか、Cloudflare が robots.txt を書き換えていないかを確かめる。`cf` コマンドで読み取れる。

```sh
cf bot-management get -z <zone>
```

見る項目は次のとおり。

- `ai_bots_protection`：`disabled` なら AI のクローラーをブロックしていない
- `is_robots_txt_managed`：`false` なら Cloudflare は robots.txt に AI 向けの行を足していない
- `fight_mode`：Bot Fight Mode
