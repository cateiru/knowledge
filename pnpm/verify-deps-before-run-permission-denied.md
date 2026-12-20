# pnpm exec の前の install が root 所有のファイルで失敗し、コマンドが見つからない

pnpm は `pnpm exec` やスクリプトを実行する前に、依存が lockfile とそろっているかを確かめて install を走らせる（`verifyDepsBeforeRun`）。この install が失敗すると、目的のコマンドも実行できない。2026年11月に pnpm 12.23 で起きた。

## 症状

Docker のコンテナ（root）が、ホストと共有しているワークスペースの `node_modules` に書き込んだ後、ホストの一般ユーザーで `pnpm exec wrangler ...` を実行すると、次のように失敗した。

```text
Error: ERR_PNPM_PACKAGE_MANAGER_PRUNE_DIRECT_DEPS_REMOVE_LINK

  × installing dependencies
  ╰─▶ Failed to remove the excluded direct dependency at "/path/to/repo/packages/<workspace>/node_modules/<dep>": Permission denied (os error 13)

[WARN] The install that runs before scripts failed, so your node_modules may be out of sync with your lockfile. Set "verifyDepsBeforeRun: false" to skip this install.
Error: ERR_PNPM_RECURSIVE_EXEC_FIRST_FAIL

  × Command "wrangler" not found
```

- 消せなかったのは、サブパッケージの `node_modules` にある root 所有のディレクトリとシンボリックリンクだった。
- このとき、ルートの `node_modules/.bin/wrangler` も無かった。いつ消えたのかは確かめていない。
- 最後の `Command "wrangler" not found` だけを見ると、依存が入っていないように見える。原因は、その前の install の失敗のほう。

## その場しのぎ: パッケージの本体を node で直接呼ぶ

ファイルの所有者を直さずに、急いでコマンドだけ実行したいときは、pnpm のストアにあるパッケージの本体を `node` で直接呼べばよい。pnpm を通さないので、事前の install も走らず、ファイルも書き換えない。

まず lockfile で、使われているバージョンを確かめる。

```sh
grep -n "^  <pkg>@" pnpm-lock.yaml
```

`node_modules/.pnpm` には、同じバージョンでも peer 依存の組み合わせごとに別のディレクトリがある。lockfile に書かれた peer 依存のバージョンと同じものを選ぶ。

```sh
ls -d node_modules/.pnpm/<pkg>@*
```

選んだディレクトリの中の実行ファイル（`package.json` の `bin` に書かれたもの）を `node` で実行する。

```sh
node node_modules/.pnpm/<pkg>@<version>_<peers>/node_modules/<pkg>/bin/<pkg>.js --version
```

wrangler の場合は `bin/wrangler.js` で、`--version` が lockfile と同じバージョンを返すことを確かめてから、本来のコマンド（`d1 migrations apply` など）を実行した。

## 失敗した install で、ルートの node_modules からも依存が消える

2026年12月に pnpm 12.25 で、サブパッケージのディレクトリで `pnpm vitest run` を実行したときにも同じエラーが出た。このときは、目的のテストは動いたものの、失敗した事前の install が途中までルートの `node_modules` を片付けていて、そのあとの `tsc --noEmit` が次のように失敗した。

```text
error TS2307: Cannot find module 'vitest' or its corresponding type declarations.
```

ルートの `node_modules` から、vitest や一部の依存のシンボリックリンクが消えていた。lockfile は変わっていなかった。上の「`.bin/wrangler` が無かった」も、同じように事前の install が消した可能性が高い（推測）。

## 根本的に直す

root 所有のディレクトリの所有者を一般ユーザーに戻してから、ホストで lockfile どおりに入れ直すと元に戻った（2026年12月に確かめた）。所有者は、ファイルを作ったコンテナの中で戻すと sudo が要らない。

```sh
docker exec <container> chown -R <uid>:<gid> /path/in/container/packages/<workspace>/node_modules
pnpm install --frozen-lockfile --prefer-offline
```

- `find packages -maxdepth 3 -user root` で、root 所有のものがほかのサブパッケージに残っていないかを先に確かめる。残っていると、同じエラーで install がまた途中で止まると考えられる（今回は 2 つのサブパッケージの分をまとめて戻したので、確かめていない）。
- `--frozen-lockfile` を付け、lockfile を書き換えずに入れ直す。

sudo を使わずにコンテナが作ったファイルを消す方法は、[sudo を使わずに、コンテナが root で作ったファイルを消す](../docker/remove-root-owned-files.md) を参照。

## 入れ直した後も tsc のエラーが消えないときは、古い増分キャッシュを疑う

2026年12月に、依存を入れ直した後も `tsc --noEmit`（TypeScript 7.0）が「Could not find a declaration file for module 'react/jsx-runtime'」など 400 件以上のエラーを出し続けた。型定義のファイルは `node_modules` に戻っていた。

`tsconfig.json` の `incremental: true` で作られる `tsconfig.tsbuildinfo` に、依存が欠けていたときの結果が残っていたのが原因だった。キャッシュを使わずに実行すると、エラーは 0 件になった。

```sh
node_modules/.bin/tsc --noEmit --incremental false
```

これで通るなら、`tsconfig.tsbuildinfo` を消して（または別の場所へ移して）`tsc` を実行し直すと、正しいキャッシュが作られる。

## 予防: 検査のコマンドは pnpm を通さずに呼ぶ

コンテナが同じ `node_modules` に書き込む環境では、検査のコマンドを `pnpm exec` や `pnpm <script>` で呼ばず、`node_modules/.bin` から直接呼ぶと、事前の install が走らない。

```sh
node_modules/.bin/vitest run
node_modules/.bin/tsc --noEmit
node_modules/.bin/biome check .
```

サブパッケージのテストは、そのディレクトリに移ってからルートの `.bin` を呼ぶ（`cd packages/<workspace> && ../../node_modules/.bin/vitest run`）。

警告にあるとおり `verifyDepsBeforeRun: false` にすれば事前の install は止まるが、今回は `.bin` にコマンドが無かったので、それだけでは実行できなかったと考えられる（試していない）。
