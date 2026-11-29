# postgres.js v4 を OpenNext と Hyperdrive で使うときは workerd 版をバンドルさせる

Next.js を @opennextjs/cloudflare で Cloudflare Workers に載せ、Hyperdrive 経由で PostgreSQL につないでいるアプリで、postgres.js を v3（3.4.9）から v4（4.1.1）に上げた。Renovate の PR は CI がすべて通っていたが、そのままでは本番（Hyperdrive 経由）でクエリが返らなくなるおそれがあった。2026年11月のこと。

## 何が問題か

postgres.js 4.1.1 のリリースノートに、次の修正がある。

> A query queued behind one with an untyped string or boolean parameter resolves on Cloudflare Hyperdrive. Such a query is described first, and 4.1.0 sent its Bind, Execute and Sync together with the next query, which never resolved through Hyperdrive. On Cloudflare Workers the next query now waits until the described one is done, as in 3.4.9.

この「Workers では後続のクエリを待たせる」動きは、`postgres` の `workerd` export（`src/cf.js`）が作るソケットにだけ付く `serial: true` で切り替わる。パッケージのソースで確かめた。

```text
package.json の exports:
  "workerd": "./src/cf.js"
  "default": "./src/index.js"

src/cf.js  : import { connect } from 'cloudflare:sockets' … serial: true
src/index.js（socket.js）: import net from 'net'
```

ところが、Next.js が `postgres` をサーバーのバンドルに取り込むと、Node.js 版（`src/index.js`、`node:net` を使う）が解決される。Workers の `nodejs_compat` で `node:net` も動くので普段は気づかないが、この場合は `serial` が付かないため、4.1.1 の修正が効かない。

ビルド成果物を調べて確かめた。変更前は `cloudflare:sockets` が含まれていなかった。

```sh
rg -c 'cloudflare:sockets' .open-next/server-functions/default/<app>/handler.mjs
```

## 対処

`next.config.ts` の `serverExternalPackages` に `postgres` を入れる。Next.js のバンドルから外れ、OpenNext がバンドルするときに `workerd` の条件で解決されるようになる。

```ts
const nextConfig: NextConfig = {
  serverExternalPackages: ["postgres"],
};
```

変更後のビルド成果物には `cloudflare:sockets` と、minify された `serial:!0` が入った。

```sh
rg -o 'serial:\s*(true|!0)' .open-next/server-functions/default/<app>/handler.mjs
```

あわせて、`package.json` の下限を修正の入った `^4.1.1` にした。

## ローカルや CI では再現しない

`opennextjs-cloudflare preview`（workerd）や CI は、Hyperdrive を通らずに PostgreSQL へ直接つなぐ。そのため、この問題はローカルでも CI でも再現しない。CI が通ったことは、本番の Hyperdrive で動くことの保証にならない。

変更後の構成を `opennextjs-cloudflare preview` で動かし、ページの表示・書き込みの API・60 並列のリクエストがすべて成功することは確かめた。本番の Hyperdrive 経由での動きは、リリース後に確かめる必要がある。

## v4 に上げるときに、ほかに確かめたこと

- drizzle-orm（0.45）の postgres-js ドライバは、`client.options.parsers` と `client.options.serializers` を書き換えて日時などの変換を止めている。v4 の `options.parsers` は型のテーブルへの Proxy で、代入がそのまま反映されるため、v4 でも効く
- v4 は `infer: false` が既定になり、`Date` のパラメータに型を付けずに送る。`timestamp`（タイムゾーンなし）や `date` の列と比べると UTC として扱われ、`date_trunc('day', ${date})` のように型が決まらない場所ではキャストが要る。日時の列がすべて `timestamptz` で、生 SQL の `Date` に `::timestamptz` を付けていれば影響はない
- `sql.array()` は削除された。使っていないかを検索する
- `CREATE INDEX CONCURRENTLY` をトランザクションの外で 1 文ずつ流す自前のマイグレーションも、v4 で動いた
