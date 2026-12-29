# Vitest の中から Miniflare の D1 を使い、テスト用の DB との違いを確かめる

2026年12月に、wrangler と一緒に入る Miniflare 5 系と Vitest 5 系で確かめた。

## いつ使うか

ふだんのテストで D1 の代わりに sql.js などを使っていると、D1 のドライバーだけの動き（`db.batch` の結果の受け取り方など）は確かめられない。新しい読み取りの形を作ったときに、一度だけ Miniflare の D1 で動かして確かめる。1 回の実行は、マイグレーションの適用も入れて数秒だった。

## 書き方

Miniflare 5 系では、コンストラクターの設定の形が変わっている。`{ modules, script, d1Databases }` をそのまま渡すと、次のエラーになる。

```text
Invalid input: expected array, received undefined（path: workers）
Unrecognized keys: "modules", "script", "d1Databases"
```

前の形の設定は `convertV4MiniflareOptions` で変換できる。

```ts
// @vitest-environment node
import { migrate } from "drizzle-orm/d1/migrator";

const { Miniflare, convertV4MiniflareOptions } = await import("miniflare");
const mf = new Miniflare(
  convertV4MiniflareOptions({
    modules: true,
    script: "export default {}",
    d1Databases: ["DB"],
  }),
);
try {
  const d1 = await mf.getD1Database("DB");
  const db = drizzle(d1, { schema });
  await migrate(db, { migrationsFolder: "./drizzle" });
  // ここで、本番と同じ関数に d1 を渡して実行する
} finally {
  await mf.dispose();
}
```

- pnpm では、直接の依存に入れていない `miniflare` を名前で import できない。一時的に確かめるだけなら、`node_modules/.pnpm/miniflare@<版>/node_modules/miniflare/dist/src/index.js` を絶対パスで import する。
- `dispose` を忘れると workerd のプロセスが残るため、`finally` で呼ぶ。
- 通ったテストの `console.log` は、Vitest の設定によっては表示されない。値を見たいときは `--silent=false` を付ける。

関連: [Drizzle の D1 の batch で、同じ列名を JOIN した SELECT の値が入れ替わる](drizzle-d1-batch-duplicate-columns.md)
