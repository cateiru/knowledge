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

## クエリ付きの URL が「重複」と判定されたとき（canonical）

robots.txt を入れた数日後（2026年12月）、Search Console から「重複しています。ユーザーにより、正規ページとして選択されていません」の通知が来た。

### 判定された URL は、直さなくてよかった

対象は `https://<host>/login?callbackUrl=/` の 1 件だけだった。未ログインで `/` を開くと、middleware が 307 でこの URL へリダイレクトする（curl で確かめた）。前回のクロールの日付は robots.txt を入れる前だったので、Google はトップをクロールしてここにたどり着いたとみられる。

この判定は「Google が別の URL を正規ページに選び、この URL はインデックスしていない」という意味になる。ログイン画面は検索結果に出したくないページなので、意図どおりと判断して直さなかった。今は robots.txt の `Disallow: /` でクロールされないので、いずれレポートから外れるか、「robots.txt によりブロックされました」に移るはず（見込み。まだ確かめていない）。

Google がどの URL を正規ページに選んだかは、Search Console の URL 検査でしかわからない。

ログイン画面に `noindex` を付けることも考えたが、やめた。robots.txt でクロールさせないページの `noindex` は、Google に読まれないためである（Google のドキュメントの仕様。挙動は確かめていない）。

### クロールさせるページには canonical を付ける

robots.txt の `Allow: /terms` は前方一致なので、`/terms?callbackUrl=...` のようなクエリ付きの URL もクロールできる。今回のアプリでは、次のクエリ付きの URL がクエリなしの URL と同じ内容を返していた。

- ログイン画面からのリンクの `/terms?callbackUrl=...`・`/privacy?callbackUrl=...`
- ヘルプの手順の導線の `/help/<記事>?householdId=...`

canonical がないと、これらも同じ「重複」の判定を受けうる。そこで、クロールさせるページだけに、クエリを除いたそのページの URL を canonical として付けた。

Next.js の metadata では、`alternates.canonical` に `./` を渡すと、ページのパスで解決される。

```ts
export const metadata: Metadata = {
  alternates: { canonical: "./" },
};
```

ルートレイアウトの `metadataBase`（ここではアクセス先のドメイン）と組み合わさり、`<link rel="canonical" href="https://<host>/terms"/>` になる。dev サーバーでは、`/terms?callbackUrl=%2Fcats` を開くと `http://localhost:3000/terms` が出た。`./` で始まる値をページのパスで解決する処理は、`next/dist/lib/metadata/resolvers/resolve-url.js` の `resolveRelativeUrl` にある。

注意する点は次のとおり。

- レイアウトの metadata に書くと、その下のすべてのページ（動的なルートも）に付く。ヘルプは、子を返すだけの `app/help/layout.tsx` を足して付けた。metadata はキーごとの浅いマージなので、ページが自分で `alternates` を書くと、レイアウトの値は上書きされる。
- `metadataBase` がないと、相対の URL は `http://localhost:<PORT>` を基準に解決される（同じファイルの `createLocalMetadataBase`）。固定の公開 URL を持たないアプリでは、ルートレイアウトの `generateMetadata` で、アクセス先のホストから `metadataBase` を作っておく。
- ルートレイアウトに置いて全ページに付けることもできるが、クロールさせるページだけにした。ログインした画面のように、クエリで内容が変わるページに付けると、canonical の意味が実際と食い違うためである。また、Android の Chrome の共有は canonical の URL を使うとされている。そうなら、クエリが落ちた URL が共有されてしまう（未確認）。
- robots.ts でクロールさせるページを足したら、sitemap.ts と canonical も合わせる。

E2E では、未ログインのままクエリ付きの URL を開き、canonical を見て確かめた。

```ts
test.use({ storageState: { cookies: [], origins: [] } });

test("クエリを除いた URL を canonical にする", async ({ page, baseURL }) => {
  await page.goto("/terms?callbackUrl=%2Fcats");
  await expect(page.locator('link[rel="canonical"]')).toHaveAttribute(
    "href",
    new URL("/terms", baseURL).toString(),
  );
});
```
