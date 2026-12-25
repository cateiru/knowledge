# GraphQL の読み取りで、副作用を 1 回のリクエストに 1 回だけ行う

「一覧を開いたときに、最新の通知を作ってから返す」のように、読み取りの前に書き込みを行う項目がある場合の注意点。2026年12月に、graphql 17.1.0、GraphQL Yoga 6.2.0、Pothos 4.18.1 で確かめた。

## 起きる問題

Query の項目は並行して実行される。画面では 1 回だけ呼んでいた処理も、GraphQL では次のようになる。

- 別名を付けて同じ項目を 2 回読む、いくつかの親から読む、と、副作用のある処理が同時に何回も動く
- 隣の「未読の件数」の項目は、処理が終わる前に数える。同じ応答の中で、一覧と件数が食い違う

## 直し方

リクエストごとに 1 つある context をキーにして、`WeakMap` に Promise を持つ。

```ts
const generations = new WeakMap<Context, Promise<void>>();

function generateOnce(ctx: Context) {
  const generation = generations.get(ctx) ?? generate();
  generations.set(ctx, generation);
  return generation;
}

/** 同じリクエストで一覧も読むなら、作り終えるまで待つ */
async function waitForGeneration(ctx: Context) {
  await Promise.resolve();
  await generations.get(ctx);
}
```

- 結果ではなく Promise を入れる。結果を入れると、1 回目が終わる前に来た 2 回目を止められない
- 件数の側では、すぐに `generations.get(ctx)` を見ない。件数の項目が一覧より前に書かれていると、まだ処理が始まっていないため。同じ階層の項目の resolver は続けて呼ばれるので、microtask を 1 つ待てば、後ろの項目も始まっている
- 一覧の resolver で認可の確認を先に `await` すると、上の前提が崩れる。副作用を始めるのは、最初の `await` より前にする。先に始めても安全な処理（本人の分だけを作るなど）であることが条件

## テストで再現する

テスト用の DB が同期的に応答すると、直す前のコードでも通ってしまう。先に `await` する処理を `setImmediate` で遅らせると、順番の問題が再現した。直す前のコードで落ちることを確かめてから直す。

## dataloader との違い

dataloader がまとめるのは、同じタイミングの呼び出しだけ。リクエスト全体で 1 回にしたいもの（副作用のある処理）には向かない。
