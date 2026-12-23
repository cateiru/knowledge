# Cloudflare Containers の Go サーバーから D1 を使う

Containers の中からは、D1 や R2 のバインディングを直接使えない。コンテナからの HTTP を Worker で受けて、バインディングにつなぐ「ゲートウェイ」を置くと使える。2026年12月に、wrangler 4.175.0 の `wrangler dev` と Docker で動かして確かめた。Cloudflare 上にはデプロイしていないため、本番での速さやコンテナの場所は分からない。

## 仕組み

```text
Worker → Durable Object → コンテナ（Go、:8080）
                              ↓ http://d1.internal/
                         Worker の WorkerEntrypoint → env.DB（D1）
```

`d1.internal` は実在しないホスト名でよい。`interceptOutboundHttp()` で登録したホスト名へのリクエストが、同じ Worker の `WorkerEntrypoint` に届く。登録はコンテナが止まるまでしか効かないため、起動のたびに行う。次は、要点だけにしたコード。

```ts
import { DurableObject, WorkerEntrypoint } from "cloudflare:workers";

export class D1Gateway extends WorkerEntrypoint<Env> {
  async fetch(request: Request) {
    const stmts = (await request.json()) as { sql: string; params: unknown[] }[];
    try {
      const results = await this.env.DB.batch(
        stmts.map((s) => this.env.DB.prepare(s.sql).bind(...s.params)),
      );
      return Response.json(results);
    } catch (error) {
      return new Response(String(error), { status: 400 });
    }
  }
}

export class Api extends DurableObject<Env> {
  async boot() {
    const container = this.ctx.container!;
    if (!container.running) {
      await container.interceptOutboundHttp("d1.internal", this.ctx.exports.D1Gateway);
      container.start({ image: container.images.base, instance: "lite", enableInternet: false });
    }
    // start() は準備ができる前に返る。/health が 200 を返すまで待ってからリクエストを送る
  }
}
```

設定は `scheduling_policy = "durable_object"` にし、`images` に Dockerfile を書く。

```jsonc
{
  "containers": [
    {
      "class_name": "Api",
      "scheduling_policy": "durable_object",
      "images": { "base": { "dockerfile": "./Dockerfile" } }
    }
  ],
  "exports": { "Api": { "type": "durable-object", "storage": "sqlite" } }
}
```

Go 側は、このゲートウェイに送る `database/sql` のドライバーを書けば、普通の DB として扱える（`driver.Connector`・`QueryerContext`・`ExecerContext` を実装する。150 行ほど）。

- JSON の数値は `UseNumber()` で読み、整数と小数を分ける。そのまま読むとすべて `float64` になる
- `Begin` はエラーを返す。黙って 1 文ずつ実行すると、まとめて取り消せるはずの書き込みが途中まで残る
- 複数の書き込みは、溜めてから 1 つの配列で送り、D1 の `batch` にする。2 文目を外部キー違反で失敗させると、1 文目の更新も取り消されることを確かめた

## ローカルでの結果

- distroless の static イメージに `CGO_ENABLED=0` の実行ファイルを入れて 18.6 MB。GraphQL（gqlgen）と Echo を含めたサーバーのメモリは約 8 MiB
- GraphQL では、dataloader で「親ごとの子の一覧」を 1 回の問い合わせにまとめる。親の数だけ D1 へ往復すると、コンテナと D1 が離れているときに遅くなる

## 使う前に知っておくこと（公式ドキュメントによる。2026年12月時点）

- `default` のスケジューリングポリシーは[非推奨](https://developers.cloudflare.com/containers/configuration/scheduling-policy/)。代わりの `durable_object` はベータ
- 地域の指定（`regions`）は `default` でしか使えない。[`durable_object` では指定できず](https://developers.cloudflare.com/containers/concepts/placement/)、コンテナが Durable Object と同じ場所で動く保証もない
- `durable_object` では、デプロイしても動いているコンテナは古いイメージのまま。`inspect()` でイメージを比べて[入れ替える処理](https://developers.cloudflare.com/containers/guides/image-management/)を自分で書く
- Worker Previews のページには[コンテナもプレビューごとに作られる](https://developers.cloudflare.com/workers/previews/resources/#containers)とあるが、デプロイのページには [`durable_object` のコンテナは対応していない](https://developers.cloudflare.com/containers/guides/deploy/#before-production)とある
- 別の Worker にコンテナを置いて Service Binding で呼ぶ場合、プレビューからの呼び出しは相手のプレビューではなく、デプロイ済みの Worker に届く。プレビュー用の DB を使う Worker を別に用意しないと、本番のデータに触れる
- 止まった状態からの起動は[1〜3 秒かかることが多い](https://developers.cloudflare.com/containers/faq/#what-are-cold-starts-how-fast-are-they)
