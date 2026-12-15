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

## 既存のアプリのエラーをつなぐとき

あとから Next.js（OpenNext）のアプリにも同じ Tail Worker をつないだ（2026年12月）。`tail_consumers` を足すだけでは、`event` のない既存の `console.error("文言", error)` は届かず、失敗の要約しか送られない。次のように対応した。

- エラーのログを出す共通の関数を作り、**送ってよい項目だけの構造化イベント**（決まった文言と例外の名前）と、**Workers Logs だけに残す詳細**（例外そのもの・ID）の 2 回に分けて console に出す。構造化イベントは引数が 1 つのものだけなので、引数を複数にした詳細は送られない。文言に ID や外から受け取った値を埋め込まない。
- `console` を直接使うと lint（Biome の `noConsole`）のエラーにし、新しいエラーのログが届かないままになるのを防ぐ。
- Next.js が捕まえた例外は `instrumentation.ts` の `onRequestError` で出す（[OpenNext の Worker で onRequestError を使う](../nextjs/opennext-on-request-error.md)）。

### 失敗しても、失敗として届かないもの

`wrangler dev` で確かめた。どちらも失敗の要約の条件（例外・異常な `outcome`・5xx）に当てはまらないので、自分で捕まえて構造化イベントを出してから投げ直す。

- **Workflows**：ステップが再試行の末に失敗してインスタンスが終わっても、`TraceItem` は `outcome: "ok"`・`exceptions: []` で届いた（`entrypoint` は Workflow のクラス名）。`run()` の中で `try`・`catch` して出したログは届く。本番の Workflows で同じかどうかは確かめていない。
- **MCP のツール**：MCP の TypeScript SDK は、ツールの中の例外を `isError` の結果にして HTTP 200 で返す。どこにもログが残らない。

### URL のパスのトークンは自分でも伏せる

Tail Worker に届く URL は Cloudflare が伏せているが、[条件](https://developers.cloudflare.com/workers/runtime-apis/handlers/tail/#tailrequest)は「16 進の数字が 32 文字以上」か「21 文字以上で、大文字・小文字・数字をそれぞれ 2 つ以上含む」。32 バイトの乱数を base64url にした 43 文字のトークンでも、数字が 1 つ以下になることがある（計算では約 0.6%）。パスのトークンだけで認証する URL（購読 URL・招待 URL など）があるときは、ここに頼らず Tail Worker でも伏せる。

アプリのパスの言葉が小文字とハイフンだけなら、「16 文字以上で、大文字か数字を含む区切り」を伏せる規則で、ルートの一覧を持たずに済む。

### ローカルで届くものを確かめる

`wrangler dev` に設定を 2 つ渡すと、送る元と Tail Worker を一緒に動かせる。

```sh
wrangler dev -c wrangler.toml -c path/to/tail-worker/wrangler.jsonc --persist-to /path/to/tmp-state
```

- 起動時に Tail Worker が `[not connected]` と出ても、実際には届いた。
- Tail Worker の `tail()` を、送信せずに変換した結果を `console.log` するものに一時的に差し替えると、送る中身をそのまま見られる。
- 空の D1（`--persist-to` に新しいディレクトリ）を使うと、テーブルがなくて D1 のエラーが起きるので、失敗したときのログを確かめやすい。
- 定期実行は `curl "http://localhost:<port>/cdn-cgi/handler/scheduled?cron=*/15+*+*+*+*"` で起動する。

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
