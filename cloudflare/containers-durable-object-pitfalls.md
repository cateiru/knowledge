# Cloudflare Containers を Durable Object から動かすときのハマりどころ

画像を加工するだけの Go のコンテナを、Service Binding で呼ばれる Worker と Durable Object から動かしたときの記録。2026年12月に、wrangler 4.176.1・`scheduling_policy = "durable_object"` で、`wrangler dev`（GitHub Actions の ubuntu-latest）を使って確かめた。Cloudflare 上にはまだデプロイしていないため、本番での動きは分からない。

## コンテナから、本文のない応答を返さない

起動の確認に使う `/healthz` が 204 を返していると、その次に送った POST が必ず失敗した。

```text
Error: Container port connection closed unexpectedly.
```

workerd は `getTcpPort()` の接続を使い回し、本文のない応答の次のリクエストで接続を切る（[cloudflare/workerd#7597](https://github.com/cloudflare/workerd/issues/7597)、2026年12月の時点で未解決）。コンテナのサーバー側では、リクエストが途中で切れたように見える。

- `/healthz` は 200 と短い本文を返す
- 呼び出し側でも、応答の本文を最後まで読んでから次を送る
- 204・304・`HEAD` への応答でも起きると報告されている
- 同じ issue には、本番で応答が Durable Object の次のイベントまで届かないことがある、という報告もある。応答を待つ時間に期限を付けておく

「起動の確認は通るのに、本番のリクエストだけがすぐ失敗する」形になるため、リクエストの大きさやヘッダーを疑って遠回りした。単体テストでは見つからず、`wrangler dev` を通したテストで初めてわかった。

## 使っていないコンテナを止める

- `ctx.container.setInactivityTimeout(ms)` で、最後のリクエストから一定の時間で止まる。2 分にすると、`wrangler dev` では約 120 秒で止まった
- `ctx.container.monitor()` を待ったままにすると、Durable Object が休めず、コンテナも止まらない。起動の失敗は `ctx.container.running` で見分け、`monitor()` は止めるときだけ使う

## 起動と、イメージの入れ替え

- `start()` は、`instance` を省くと小さい `lite`（256 MiB）になる。必要な大きさを必ず書く
- `start()` は、サーバーがリクエストを受け取れるようになる前に返る。健康診断のパスが通るまで待つ
- デプロイしても、動いているコンテナは古いイメージのまま残る。リクエストの前に `inspect()` のイメージと `ctx.container.images` の値を比べ、違えば止めて起動し直す
- `inspect()` のイメージは、起動の途中は空の文字列になる。空を「違うイメージ」とみなすと、起動のたびに止めてしまう

## デプロイの順番

ほかの Worker の `services` に、まだデプロイしていない Worker を書くと、そのデプロイが失敗する。プレビューのデプロイでも同じ。呼ばれる側を先にデプロイする。

```text
Service binding '<BINDING>' references Worker '<worker>' which was not found. [code: 10143]
```

`next dev`（getPlatformProxy）では、呼ばれる側が動いていなくても起動でき、呼ぶと 503 と `Worker "<worker>" not found. Make sure it is running locally.` が返る。503 を「今は使えない」として扱っておけば、ローカルの開発で特別扱いが要らない。

## 本番の起動の時間と、自動デプロイ

`basic`（1/4 vCPU・1 GiB）で、20 MB ほどの distroless のイメージを本番で動かして測った（2026年12月）。

- デプロイした直後の 1 回目は、起動を含めて約 5.5〜7 秒
- 数分止まった後の 1 回目は約 0.7 秒。何時間も使わなかった後は測っていない
- 動いているときは、`--cpus=0.25` にした手元のコンテナより 3 倍ほど速かった。手元の値は、遅いほうに見積もった目安になる

Workers Builds（Git 連携の自動デプロイ）でも、`wrangler deploy` の中の Docker のビルドがそのまま動いた。追加の設定は要らなかった。

## 手元と CI

- `wrangler dev`・`wrangler deploy` は `docker build --load` を使う。buildx がないと `unknown flag: --load` で失敗する
- 手元の Linux では、補助のコンテナ（名前が `-proxy` で終わるもの）だけが動いて本体が作られず、起動が終わらないことがあった。原因は分かっていない。GitHub Actions では動いたため、通しのテストは CI で動かした
