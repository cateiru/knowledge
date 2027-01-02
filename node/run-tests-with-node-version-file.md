# 手元の Node.js が `.node-version` より古いと、一部のテストだけが落ちる

2027年1月に、クラウドのコンテナで Vitest をすべて流したら、変更と関係のないテストが 3 件だけ落ちた。

```text
TypeError: undefined is not a function
 ❯ new RegExp(`^${pattern.split("*").map(RegExp.escape).join(".*")}$`)
```

原因は、コンテナに入っていた Node.js が 22 で、プロジェクトの `.node-version` は 26 だったこと。`RegExp.escape` が Node.js 22 にはなかった。

```sh
node -e 'console.log(process.version, typeof RegExp.escape)'
```

- Node.js 22.24.0 では `undefined`、26.15.0 では `function` になった。ほかの版では確かめていない。
- `map(RegExp.escape)` のように関数として渡していると、エラーは `undefined is not a function` になり、`RegExp.escape` の名前が出ない。スタックトレースの行を見て気づける。
- 新しい機能を使うところだけが落ちるので、ほとんどのテスト（このときは約 4,500 件）は通る。版の違いより、自分の変更やテストの不具合を疑いやすい。関係のないテストが落ちたら、先に `node -v` と `.node-version` を比べる。

## 環境を変えずに、合う版で流し直す

nodejs.org の配布物を一時的なディレクトリに展開し、そのコマンドの間だけ `PATH` の先頭に置く。入っている Node.js は変わらない。

```sh
project=/path/to/project
work=$(mktemp -d)
version=$(tr -d 'v \n' < "$project/.node-version")
file="node-v${version}-linux-x64.tar.xz"

cd "$work"
curl -fsSLO "https://nodejs.org/dist/v${version}/${file}"
curl -fsSLO "https://nodejs.org/dist/v${version}/SHASUMS256.txt"
grep " ${file}\$" SHASUMS256.txt | sha256sum -c && tar xf "$file"

cd "$project"
PATH="$work/node-v${version}-linux-x64/bin:$PATH" node node_modules/vitest/vitest.mjs run <落ちたテスト>
```

- `.node-version` に `26` のようなメジャーだけが書いてあるときは、配布物の URL にならないので、版を最後まで指定する。
- `SHASUMS256.txt` との照合は、ダウンロードが壊れていないことの確認。署名までは確かめていない。
- `pnpm test` ではなく `node` で Vitest を直接動かしたのは、使う Node.js をはっきりさせるため。
- このときは、落ちていた 3 件を含めてすべて通った。

nodenv を使っている手元の環境に入れるときは、[node-build の定義が古くて、nodenv で Node.js を入れられないとき](nodenv-install-from-tarball.md) を参照。
