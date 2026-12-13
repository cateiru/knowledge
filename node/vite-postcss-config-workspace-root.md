# Vite は、モノレポのルートの PostCSS の設定も読む

## 状況

pnpm のモノレポで、ルートにメインアプリ（Next.js）の `postcss.config.mjs` があり、`packages/<pkg>/` に Vite で作る管理画面・Storybook・Astro の LP があった。
CI で「どのファイルを変えたらパッケージの VRT を実行するか」を決めるとき、ルートの `postcss.config.mjs` がパッケージの見た目に関わるかを確かめた。

## Vite の探し方

2026年12月に、Vite 8.4 の `dist/node/chunks/node.js` を読んで確かめた。

- PostCSS の設定は、`config.root`（パッケージのディレクトリ）から親へさかのぼって探す（postcss-load-config と lilconfig）。
- 探すのを止める場所（`stopDir`）は `searchForWorkspaceRoot(config.root)`、つまりワークスペースのルート（`pnpm-workspace.yaml` のあるディレクトリ）。
- `stopDir` かどうかは、そのディレクトリの中を探したあとに確かめる。ワークスペースのルートそのものも探す対象に入る。

そのため、パッケージに自分の `postcss.config.*` がなければ、ルートの `postcss.config.mjs` が Vite・Storybook（Vite のビルダー）・Astro のビルドにも効く。

## 確かめ方

```sh
grep -n "searchPath\|stopDir" node_modules/.pnpm/vite@<version>/node_modules/vite/dist/node/chunks/node.js
```

`const stopDir = searchForWorkspaceRoot(config.root);` と、探すループの中の `if (dir === stopDir || dir === parentDir(dir)) break` を見る。

## どうしたか

パッケージの VRT を実行するかを決めるパターンに、ルートの `postcss.config.mjs` を足した。
パッケージに PostCSS の設定を効かせたくないときは、パッケージに空ではない自分の設定を置くか、Vite の `css.postcss` で設定を直接渡す（どちらも試してはいない）。
