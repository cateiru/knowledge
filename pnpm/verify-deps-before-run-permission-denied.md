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

## 根本的に直す

所有者を戻せば、pnpm の事前の install も通るはず（今回は直していないので確かめていない）。sudo を使わずにコンテナが作ったファイルを消す・所有者を戻す方法は、[sudo を使わずに、コンテナが root で作ったファイルを消す](../docker/remove-root-owned-files.md) を参照。

警告にあるとおり `verifyDepsBeforeRun: false` にすれば事前の install は止まるが、今回は `.bin` にコマンドが無かったので、それだけでは実行できなかったと考えられる（試していない）。
