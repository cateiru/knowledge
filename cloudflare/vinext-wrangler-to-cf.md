# vinext のプロジェクトを wrangler から cf に移す

2026年12月に Cloudflare CLI（`cf`）1.0 が GA になり、wrangler からの置き換えが勧められた。
vinext（Vite で動かす Next.js）で Cloudflare Workers に出している静的なサイトを、wrangler から `cf` に移したときのメモ。
使ったバージョンは `cf` 1.0.0、`@cloudflare/vite-plugin` 2.0.1、`vinext` 1.4.8、`@vinext/cloudflare` 1.5.1。

## cf migrate は使えなかった

移行の公式の手順は `cf migrate` で、`wrangler.jsonc` から `cloudflare.config.ts` を作ってくれる。
しかし、すでに `vite.config.ts` に `cloudflare()` プラグインがあるプロジェクトでは、次のエラーで止まった。

```text
Error: expected the current project not to be already configured
```

`--dry-run` でも `--force` でも同じだった。`cf` のソースを読むと、`cf migrate` はまずプロジェクトを解析し、
フレームワークが見つかると「自動設定」の処理を呼ぶ。その処理は「まだ設定されていないこと」を前提にしていて、
Vite と Cloudflare Vite plugin がそろったプロジェクトは「設定済み」と判定されるため、必ずここで止まる。
vinext のプロジェクトは Next.js として検出され、同じく設定済みと判定された。

`vinext init --platform=cloudflare` も、既存の wrangler の設定があると「先に `cloudflare.config.ts` へ移して」と
エラーにする作りなので、移行には使えない。結局、`cloudflare.config.ts` は手で書いた。
`vinext init` が新しいプロジェクトに生成するひな形と、`cf/config` の型定義（`@cloudflare/config` の `.d.mts`）を見て書くと迷わない。

## wrangler.jsonc と cloudflare.config.ts の対応

キーはすべて camelCase になる。今回使ったものの対応は次のとおり。

| wrangler.jsonc | cloudflare.config.ts |
| --- | --- |
| `name` | `worker.name` |
| `main` | `worker.entrypoint`（vinext は `"vinext/server/fetch-handler"`） |
| `compatibility_date` | `worker.compatibilityDate` |
| `compatibility_flags` | `worker.compatibilityFlags` |
| `preview_urls` | `worker.previewUrls` |
| `assets.binding` | `worker.env` に `bindings.assets()` |
| `cache` | `worker.cache`（`{ enabled: true }` のまま） |
| `routes` の `custom_domain: true` | `worker.domains`（ホスト名の文字列の配列） |
| `workers_dev` | `worker.workersDev` |

```ts
import { bindings, defineConfig, defineWorker } from "cf/config";

export default defineConfig({
  worker: defineWorker({
    name: "<worker-name>",
    entrypoint: "vinext/server/fetch-handler",
    compatibilityDate: "<yyyy-mm-dd>",
    compatibilityFlags: ["nodejs_compat"],
    previewUrls: true,
    env: {
      ASSETS: bindings.assets(),
    },
    cache: {
      enabled: true,
    },
    domains: ["<domain>"],
  }),
});
```

- アセットのディレクトリを指定するキーはない。Vite のクライアントビルドの出力が使われる。
- `domains` の文字列は本番のトラフィックだけに使われる。プレビューにも使うときは `{ hostname, production, previews }` のオブジェクトで書く。
- `workers.dev` の既定値は、wrangler も `cf` も「ルート・ドメインがあれば無効、なければ有効」で同じだった。
  wrangler 4.166.0 のソースと `cf/config` の型の説明で確かめた。ドメインがある Worker なら、書かなくても挙動は変わらない。

## Vite plugin 2.x で変わること

`cf` は `@cloudflare/vite-plugin` 2.x を必須にしている（1.x のままだと非対応と判定される）。
`vite.config.ts` の `cloudflare({ viteEnvironment: { name: "rsc", childEnvironments: ["ssr"] } })` はそのまま使えた。

- `vite build` の出力先が `.cloudflare/output/v1/`（Build Output）になる。1.x のころの `dist/server/wrangler.json` は作られない。
  `.cloudflare/output/v1/workers/default/worker.config.json` に、名前・互換性・ドメイン・バインディングなどがまとめて入るので、
  移行前に生成されていた `dist/server/wrangler.json` と見比べると、設定の写し漏れに気づける。
- `.cloudflare/` には生成された型（`.cloudflare/types/index.d.ts`）やローカルの状態も入るので、まるごと `.gitignore` に入れる。
- **Worker のソースマップは、Worker の `observability` を有効にしたときだけ出力される。**
  1.x のころは `upload_source_maps: true` が付いていたが、これは移行されない。
  元のコードの位置付きのスタックトレースが要るなら、`observability: { enabled: true }` を書くか、
  Vite の `environments.<名前>.build.sourcemap` を指定する（`build.sourcemap` を全体に付けるとクライアントにも出るので注意）。

## スクリプトの置き換え

| これまで | これから |
| --- | --- |
| `wrangler types --env-interface ...` | `cf workers types`（`.cloudflare/types/index.d.ts` に出力） |
| `wrangler dev --config dist/server/wrangler.json` | `vite preview`（Workers のランタイムで本番ビルドを動かせる。`--port` も渡せる） |
| `vinext-cloudflare deploy --config dist/server/wrangler.json` | `vinext-cloudflare deploy` |

- `.cloudflare/types` はドットで始まるディレクトリなので、`tsconfig.json` の `**/*.ts` には含まれない。
  バインディングの型を使うなら `include` に明示する。バインディングを使っていないなら、入れなくてよい。
- デプロイせずに設定を確かめるには、次の 2 つが使えた。どちらも認証なしで動く。

```sh
pnpm exec vinext-cloudflare deploy --dry-run
pnpm exec cf deploy --prebuilt --dry-run
```

## Workers Builds の設定

wrangler のコマンドを設定したままだと、wrangler を外した時点でデプロイが `Command "wrangler" not found` で失敗する。
vinext のドキュメント（Deploy with Workers Builds）では、次のように設定するよう案内されている。

- ビルドコマンド: 空欄（デプロイ・プレビューのコマンドがそれぞれビルドするため）
- デプロイコマンド: `pnpm run deploy:vinext`（中身は `vinext-cloudflare deploy`）
- 本番以外のブランチのデプロイコマンド: `pnpm exec vinext-cloudflare previews deploy`

本番の main がまだ wrangler のコマンドで動いているあいだに設定だけ先に変えると、main のデプロイが壊れる。
移行の PR をマージするときに一緒に変える。PR のブランチの Workers Builds は古い設定で動くので、PR では失敗するのが正しい。

### cf でビルドの設定を変える

ダッシュボードを開かなくても、`cf builds workers` で設定を読み書きできた（2026年12月、`cf` 1.0.0）。

- `cf builds workers get` / `edit` の引数は、Worker の名前ではなく **script tag**（32 桁の16進数）。
  名前を渡すと、中身のない `APIError` だけが出る。tag は、その Worker のビルドを 1 つ `cf builds get <build-uuid>` で取り、
  `trigger.external_script_id` を見ると分かる。
- `cf builds list` は `--worker <script-tag>` で指定する。出力の 1 行目は `result_info: {...}` で、2 行目からが JSON の配列。
  `jq` に渡すときは 1 行目を飛ばす（`sed '1d'`）。

```sh
pnpm exec cf builds workers get <script-tag>
pnpm exec cf builds workers edit <script-tag> \
  --production-settings-build-command "" \
  --production-settings-deploy-command "pnpm run deploy:vinext" \
  --dry-run
```

`--dry-run` を付けると、送る PATCH の本文が表示されるだけで何も変わらない。中身を確かめてから外して実行する。
ビルドコマンドは `""` を渡すと空欄になった。

PR をマージした直後に走った main のビルドは、古いコマンドのまま失敗している。設定を変えたあと、
次のコマンドで main のビルドを新しい設定でやり直した。`cf builds retry` ではなく `create` を使うと、今の設定でビルドされる。

```sh
pnpm exec cf builds create <script-tag> --branch main
pnpm exec cf builds get <build-uuid>   # status が stopped、build_outcome が success になるまで待つ
```

### 本番以外のブランチは、Worker Previews への切り替えが要る

`vinext-cloudflare previews deploy` は、`isPreview` を付けてビルドしたあと、中で `cf previews deploy --prebuilt` を呼ぶ。
つまり [Worker Previews](worker-previews.md) 用のコマンドで、以前から Workers Builds につないでいる Worker
（本番以外のブランチが `wrangler versions upload` の旧方式のまま）では、そのままでは使えない。

- **Worker Previews への切り替えは元に戻せない。**
- 旧方式のまま wrangler を外すだけなら、`pnpm exec cf workers versions create --prebuilt`（ビルドコマンドは `pnpm run build:vinext`）が
  `wrangler versions upload` の代わりになる。手元の `--dry-run` は通ったが、Workers Builds では試していない。

切り替えは、ダッシュボードの「Set up Worker Previews」のほかに `cf` でもできた。`--deploy-command` を省くと、
`wrangler versions upload` を `wrangler preview` に書き換えようとする（書き換えられないと 400）。

```sh
pnpm exec cf builds workers migrate-to-previews <script-tag> \
  --deploy-command "pnpm exec vinext-cloudflare previews deploy" --dry-run
pnpm exec cf builds workers migrate-to-previews <script-tag> \
  --deploy-command "pnpm exec vinext-cloudflare previews deploy" --force   # 元に戻せない
```

切り替えると、旧トリガーのビルドコマンド（`pnpm run build:vinext`）が Previews Base に引き継がれる。
`vinext-cloudflare previews deploy` は自分でビルドするので、空にしておく。

```sh
pnpm exec cf builds workers edit <script-tag> --previews-base-config-build-command ""
```

切り替えたあとに分かったこと。

- 旧トリガーで失敗したビルドは `cf builds retry` できなくなった（中身のない `APIError`）。旧トリガーが消えるためと思われる。
- Preview はブランチに push すると作られる。Preview を作るコマンドはなく、ビルドは `cf builds list` には出ない。
  `cf builds previews list --worker <script-tag>` で Preview の ID を調べ、`cf builds previews list-builds <preview-id> --worker <script-tag>` で見る。
- 確かめるために一時ブランチ（空コミット）を push したところ、Preview のビルドが成功した。
  `cloudflare.config.ts` に Preview 用の設定は何も書いていない（バインディングは `ASSETS` だけ）が、それで動いた。
- Preview は `auto_delete: true` で作られ、ブランチを消すと 30 秒ほどで Preview も消えた。

Workers Builds のログは、ダッシュボードを開かなくても `cf builds logs` で読める。ビルドの UUID は、
GitHub のチェックの詳細に出るダッシュボードの URL の末尾にある。ログは途中で切れるので、
結果の `truncated` が `true` のあいだは `cursor` の値を `--cursor` に渡して続きを取る。

```sh
pnpm exec cf builds logs <build-uuid> > page0.json
pnpm exec cf builds logs <build-uuid> --cursor <前の結果の cursor> > page1.json
```

## 公開直後のパッケージを入れる

GA の直後は、`cf` 1.0.0 やその依存が pnpm の `minimumReleaseAge` に引っかかって入らなかった。
その場合の対処は [pnpm の minimumReleaseAge に、公開直後のパッケージだけ例外を作る](../pnpm/minimum-release-age-exclude.md) にまとめた。
