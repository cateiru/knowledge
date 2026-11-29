# Workers Rate Limiting のバインディングで、短時間の大量のリクエストを止める

Cloudflare Workers の [Rate Limiting のバインディング](https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/) を使うと、Worker の中から `env.<BINDING>.limit({ key })` を呼ぶだけで、キーごとに上限を超えたかが分かる。D1 や KV に数を書き込まないので、未ログインで呼べるエンドポイント（OAuth の Dynamic Client Registration など）を、DB に触れる前に止められる。

2026年11月に、OpenNext で動かしている Next.js のアプリへ入れたときの記録。

## 設定

`wrangler.toml` に、上限ごとに 1 つずつバインディングを書く。

```toml
[[ratelimits]]
name = "<BINDING>"
namespace_id = "<整数>"
simple = { limit = 10, period = 60 }
```

- `period` は 10 か 60（秒）だけ。wrangler の設定のスキーマ（`config-schema.json`）でも、この 2 つの値だけを受け付ける。
- `namespace_id` は整数を文字列で書く。アカウントの中で一意にする。同じ ID のバインディングは、別の Worker でも数を共有する（ドキュメントより）。
- 上限ごとにバインディングを分ける。上限が同じで用途が違うもの（トークンの発行とテスト通知など）は、1 つのバインディングにまとめ、キーに用途を含めて数を分ければよい。

### Worker Previews

Worker Previews（`wrangler preview`）は本番のバインディングを引き継がない。`[[previews.ratelimits]]` にも書ける（wrangler 4.167 の設定のスキーマの `PreviewsConfig` にある）。本番と数を共有しないよう、`namespace_id` は別の値にする。

```toml
[[previews.ratelimits]]
name = "<BINDING>"
namespace_id = "<本番とは別の整数>"
simple = { limit = 10, period = 60 }
```

Workers Builds のプレビューのビルドで、この設定が受け付けられることを確かめた。

### 型

`wrangler types` を実行すると、`Env` に `<BINDING>: RateLimit;` が入る。ただし、生成したときの workerd の版が古いと、`RateLimitOptions` に `delta` がない（`key` だけ）。生成し直すとランタイムの型全体が変わって差分が大きくなるため、使う側で型を補った。

```ts
type WeightedRateLimit = {
  limit(options: { key: string; delta?: number }): Promise<RateLimitOutcome>;
};
```

ドキュメントによると、`delta` の型は `@cloudflare/workers-types` の 5.20261106.1 以降に入っている。

## 呼び方

```ts
const { success } = await env.<BINDING>.limit({ key: "<scope>:user:<userId>" });
if (!success) {
  return new Response("Too Many Requests", {
    status: 429,
    headers: { "Retry-After": "60" },
  });
}
```

- `Retry-After` には `period` の秒数を入れる。数は期間ごとに戻るため、それ以上待たせる必要はない。
- 同じバインディングを複数の用途で使うときは、キーの先頭に用途（スコープ）を付ける。

### 重み（delta）

`limit({ key, delta })` で、1 回の呼び出しを何回分と数えるかを変えられる。アップロードを件数だけでなく大きさでも数えたいときに使える（例: 5 MiB ごとに 1）。

ドキュメントに書かれている動き:

- `delta` は正の整数。それ以外は例外になりうる。
- 今の数が上限より小さければ、`delta` で上限を超える場合でも通す。
- 断った（`success: false`）呼び出しは数えない。
- ローカル（`wrangler dev`・Miniflare）で `delta` を使うには wrangler 4.157 以降が必要。

### 数の性質

- 数は Cloudflare のロケーションごとで、全体で 1 つの数ではない。手元の数で判定し、ほかのインスタンスへは後から伝わるため、上限を少し超えて通ることがある（ドキュメントより）。厳密な上限が要るなら Durable Objects を使う。
- 何回止めたかはダッシュボードに出ない。Workers Logs で 429 の応答を探す。

## キーの決め方

- ドキュメントは、IP アドレスをキーにすることを勧めていない。携帯の回線などで、多くの人が同じ IP アドレスを使うため。ログインしてから使う経路は、ユーザー ID をキーにした。
- 未ログインで呼べる経路（OAuth の登録・トークン、ログイン）は、IP アドレス（`CF-Connecting-IP`）しか使えない。上限は緩めにする。
- IPv6 は回線に /64 がまるごと割り当てられることが多く、アドレスを変えながら送れば数を逃れられる。先頭の 64 ビットでまとめた（`2001:db8:1:2::/64` のような値をキーにする）。`::` の省略、IPv4 射影アドレス（`::ffff:192.0.2.1`）、ゾーン ID（`%eth0`）があっても同じ値になるようにそろえる。
- `CF-Connecting-IP` がない（ローカルなど）ときは、`unknown` という 1 つのキーにまとめた。

## 失敗したときは通す

バインディングがない環境（テスト・設定漏れ）や、`limit()` が例外を投げたときは、制限しない（fail open）ようにした。止める仕組みのせいで、ふだんの操作ができなくなるのを避けるため。設定漏れに気づけるよう、例外はログに出す。

## OpenNext（Next.js）で使うとき

- Route Handler・Server Action からは `getCloudflareContext().env` でバインディングを取れる。wrangler のコードを読んだ限りでは、`next dev`（`initOpenNextCloudflareForDev` が使う `getPlatformProxy`）でも Miniflare のバインディングとして作られる（動かしては確かめていない）。
- カスタムのエントリポイント（`src/worker.ts` など）で OpenNext のハンドラを包んでいるなら、未ログインの経路はそこで止めると、Next.js や OAuth のライブラリに渡す前に断れる。ただし `next dev` はこのエントリポイントを通らない。
- e2e をローカルで並列に流すと、1 人のテストユーザーで短時間に多くの書き込みをする。すべての書き込みに一律の上限を掛けると、e2e が誤って止められるおそれがある。今回はそのため、対象を重い操作に絞った（試してはいない）。

### Worker 専用のモジュールを Next.js 側から import しない

`@cloudflare/workers-oauth-provider` を import するモジュールは `cloudflare:workers` に依存する。Next.js の Route Handler や Vitest（node）から読み込むと、次のエラーで失敗する。

```text
Error: Only URLs with a scheme in: file, data, and node are supported by the default ESM loader. Received protocol 'cloudflare:'
```

OAuth のパスの定数を、Worker のエントリポイントとレート制限の処理の両方で使いたかったため、定数だけを依存のない別のモジュールに分けた。429 のヘッダーを作る関数なども、Next.js 側から使うものは同じく分けておく。
