# Tail Worker で Workers のログを Mackerel のログ（OTLP）に送る

Cloudflare Workers のログ（監査ログなど）を D1 に書かずに残したいときに、Tail Worker で受け取り、Mackerel のログ機能に OpenTelemetry のログ（OTLP/HTTP の JSON）として送った方法。2026年12月に実装した。

単体テストまでは確かめたが、この時点では実際の Mackerel への送信は確かめていない。Mackerel 側の仕様は公式ドキュメントで確かめた内容。

## 構成

- 送る元の Worker（producer）の wrangler の設定に `tail_consumers` を書く。
- Tail Worker（consumer）は `tail(events, env)` だけを持つ Worker にする。HTTP のリクエストは受けないので、`workers_dev` と `preview_urls` を `false` にする。
- Tail Worker で `TraceItem` を OTLP の `ExportLogsServiceRequest`（JSON）に変換し、Mackerel に `fetch` で送る。

```jsonc
// 送る元の Worker の wrangler.jsonc
"tail_consumers": [{ "service": "<tail-worker-name>" }]
```

```ts
// Tail Worker
export default {
  async tail(events, env) {
    await forwardToMackerel(events, env.MACKEREL_API_KEY, { observedAt: Date.now() });
  },
} satisfies ExportedHandler<Env>;
```

## Mackerel の受け口（2026年12月時点）

公式ドキュメントで確かめた内容。

- エンドポイントは `https://otlp.mackerelio.com:4318`。ログは OTLP/HTTP の `/v1/logs` に送る。
- 認証はヘッダー `Mackerel-Api-Key`。**Write 権限**の API キーが必要。
- 2026年10月から、protobuf だけでなく JSON（`http/json`）でも受け付ける。Workers では protobuf のライブラリを入れずに JSON で送れる。
- Collector を経由せず、アプリから直接送ってもよい（公式は Collector を推奨）。
- ログの検索画面では `service.namespace` と `service.name` の組でサービスを選ぶ。`service.name` が空だと表示されない。
- Mackerel 側でサービスを事前に作る必要はなかった。`service.namespace`・`service.name` を付けたログを送ると、検索画面のサービスの選択肢に出てきた（2026年12月に確認）。ホストの監視で使う「サービス／ロール」とは別物で、ドキュメントにも事前に作る手順はない。
- **キーと値で絞り込めるのは、ログの本文（body）が JSON の構造化ログのときだけ**。OTLP の属性（Resource Attributes・Log Record Attributes）は一覧で見えるが、絞り込みの条件にはできない。絞り込みたい項目は本文の JSON に入れる。
- レベルの絞り込みは既定で ERROR と WARN だけ。INFO のログを探すときは INFO も選ぶ。
- Free プランは月 1GB まで送れ、30 日保存される。

## OTLP の JSON の書き方

protobuf を JSON にしたもので、次の点を間違えやすい。

- キーは lowerCamelCase（`resourceLogs`・`scopeLogs`・`logRecords`・`timeUnixNano`）。
- 64 ビットの整数（`timeUnixNano`・`observedTimeUnixNano`・属性の `intValue`）は **10 進の文字列**にする。`TraceLog.timestamp` はミリ秒なので、`BigInt` でナノ秒にする。
- `severityNumber` は数値（DEBUG 5、INFO 9、WARN 13、ERROR 17）。`severityText` も付けておく。

```ts
function toUnixNano(milliseconds: number): string {
  return (BigInt(Math.trunc(milliseconds)) * 1_000_000n).toString();
}

const body = {
  resourceLogs: [
    {
      resource: {
        attributes: [
          { key: "service.namespace", value: { stringValue: "<namespace>" } },
          { key: "service.name", value: { stringValue: item.scriptName ?? "unknown" } },
        ],
      },
      scopeLogs: [
        {
          scope: { name: "<tail-worker-name>" },
          logRecords: [
            {
              timeUnixNano: toUnixNano(log.timestamp),
              observedTimeUnixNano: toUnixNano(Date.now()),
              severityNumber: 9,
              severityText: "INFO",
              body: { stringValue: JSON.stringify(event) },
              attributes: [
                { key: "http.response.status_code", value: { intValue: "200" } },
              ],
            },
          ],
        },
      ],
    },
  ],
};
```

`service.name` は送る元の Worker 名（`TraceItem.scriptName`）にし、`scriptName` と `scriptVersion.id` の組ごとに resource を分けた。Worker Previews から届いた記録は `TraceItem.preview` が入るので、`deployment.environment.name` を `preview` にして区別できる。

## console の出力を丸ごと送らない

最初は `TraceItem.logs`（console の出力）と `exceptions` をすべて送る形で書いたが、設計のレビューで次の指摘を受けて、送るものを絞った。

- Hono は捕まえた例外を `console.error` に出す。D1（Drizzle）のエラーのメッセージには SQL のパラメーターが入りうる。どちらも、利用者が入力した本文などが外部のサービスに出てしまう。

そこで、送るのを次の 2 つだけにした。

- **構造化イベント**：送る元が `event`（文字列）を持つオブジェクトを 1 つだけ console に渡したもの（`console.info({ event: "admin.audit", ... })`）。外に出してよい項目だけで作ったオブジェクトに、送る元が `event` を付けることで「送ってよい」と決める。本文はそのオブジェクトの JSON にするので、Mackerel で `event` などのキーで絞り込める。
- **失敗の要約**：例外・異常な `outcome`・5xx の応答で終わった実行を、例外の名前だけの ERROR 1 件にしたもの。メッセージとスタックは送らず、詳細は Workers Logs で Ray ID（リクエストの `cf-ray` ヘッダー）から探す。

送る元ではオブジェクトのまま console に渡す。Workers Logs ではオブジェクトのキーで検索でき、Tail Worker では `TraceLog.message`（引数の配列）の 1 つ目がそのオブジェクトになる。

`outcome` の `canceled` と `responseStreamDisconnected` は、ブラウザが応答の途中で接続を切ったときなどにも起きるので、異常として扱わなかった。

リクエストのヘッダー（Cookie や Access の JWT）は送らない。URL もパスだけにしてクエリは送らない。Tail Worker に届く URL やヘッダーは、ID や秘密のように見える部分が Cloudflare に伏せられていることがある（`getUnredacted()` で元の値を取れる）。

## 送れなかったとき

- 1 回の送信は `AbortSignal.timeout()` で打ち切る（5 秒にした）。
- 送り直すのは、通信の失敗と、OTLP の仕様で送り直してよいとされる 429・502・503・504 だけにした（最大 3 回）。キーの誤り（401 など）は送り直しても意味がない。
- 成功の応答に `partialSuccess.rejectedLogRecords` が入っていたら、一部だけ受け付けられなかった。全体を送り直すと受け付けたログが重なるので、送り直さずに警告を残す。
- Tail Worker の失敗は送る元の応答には影響しない。失敗は Tail Worker 自身の Workers Logs に残す。Tail Worker 自身には `tail_consumers` を付けない（自分のログを自分に送り続けてしまう）。

次のときはログが欠けうるので、漏れなく残る前提にはしない。

- 送り直しても送れなかったとき
- 1 回の実行のログが Tail Worker の受け取れる量を超えて切り詰められたとき（`TraceItem.truncated` が `true` になる）

## デプロイの順番とプレビュー

- **Tail Worker を先にデプロイする**。まだない Worker を `tail_consumers` に書くと、送る元のデプロイが失敗する。PR を分けるときは、Tail Worker の追加と、送る元に `tail_consumers` を足す変更を別にし、間に Tail Worker のデプロイとシークレットの設定を挟む。
- `tail_consumers` は wrangler の設定の `previews`（Worker Previews）には引き継がれない。プレビューのログも送るなら `previews` にも書く。
- Tail Workers は Workers の Paid プランで使え、送る元の実行のたびに動き、Tail Worker の CPU 時間で課金される。

## 型

`wrangler types` は wrangler の設定にないシークレットの型を作らない。`worker-configuration.d.ts` の `Env` に合わさるよう、import も export もない `.d.ts` で足した。

```ts
// src/env.d.ts
interface Env {
  MACKEREL_API_KEY?: string;
}
```

## 代わりの方法

Workers Logs には OTLP の送り先（destination）を設定する機能があり、認証のヘッダーを付けて送れる。Tail Worker がいらず構成は減るが、送る前に項目を選べないので、利用者のデータが混ざりうるログには Tail Worker を選んだ。
