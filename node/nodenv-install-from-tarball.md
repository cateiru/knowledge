# node-build の定義が古くて、nodenv で Node.js を入れられないとき

プロジェクトの `.node-version` が新しいパッチ版に上がると、node や pnpm を動かしたときに次のように言われる。

```text
nodenv: version `<version>' is not installed (set by /path/to/project/.node-version)
```

パッケージマネージャーで入れた `node-build` の定義が追いついていないと、`nodenv install <version>` でも入れられない。まず `node-build` を更新できないか確かめ、できなければ nodejs.org の配布物を手で入れる。

## まず node-build を更新できるか確かめる

2026年11月に、Arch Linux で AUR の `nodenv-node-build` を更新して解決した。

手元の `node-build` に、その版の定義があるかを見る。

```sh
nodenv install --list-all | grep '^<major>\.'
```

- `--list`（`-l`）は系列ごとに最新の版しか出さない。2026年12月に、`--list` で `26.` を探すと `26.13.1` しか出ず定義がないように見えたが、`--list-all`（`-L`）では `26.12.1` が出て、そのまま `nodenv install 26.12.1` で入れられた。古いパッチ版を探すときは `--list-all` を使う。
- 定義のファイルは、パッケージで入れた node-build なら `/usr/share/node-build/<version>` にある。

なければ、手元の版と AUR の版を比べる。

```sh
pacman -Q nodenv-node-build
yay -Si nodenv-node-build
```

AUR のほうが新しければ、その版の node-build に目当ての定義が入っているかを GitHub で確かめる。

```sh
gh api 'repos/nodenv/node-build/contents/share/node-build/<version>?ref=v<node-build-version>' --jq .name
```

- zsh では、引数を引用符で囲まないと `?` がグロブとして扱われ、`no matches found` で止まる。
- 定義があればファイル名が返る。なければ 404 になる。AUR の更新を待つか、後述の手順で手で入れる。

## yay で node-build を更新する

```sh
yay -S nodenv-node-build
```

途中で次のことを聞かれる。

- 「パッケージをクリーンビルドしますか？」：前の版のビルドファイルが `~/.cache/yay/` に残っているので `A`（全て）にした。
- 「差異を表示しますか？」：PKGBUILD の差分を見ないなら `N`。見るべき点は [パッケージ更新時のサプライチェーンの確認](../arch-linux/supply-chain.md) を参照。
- インストールの確認と `sudo` のパスワード。

`sudo` のパスワードを入力するので、Claude Code などのエージェントには任せられない。自分のターミナルで実行する。

更新したら、Node.js を入れる。こちらは `sudo` は要らない。nodejs.org のビルド済みの配布物を取ってきて展開するだけなので、すぐ終わる。

```sh
nodenv install <version>
nodenv rehash
node -v
```

## 新しい版に pnpm を入れ直す

nodenv では、`npm i -g` で入れたコマンドが Node.js の版ごとに分かれている。新しい版を入れただけでは pnpm がなく、次のように言われる。

```text
nodenv: pnpm: command not found

The `pnpm' command exists in these Node versions:
  <old-version>
```

Node.js 25 以降は corepack も同梱されていないので（[Node.js 25 以降のイメージで `corepack enable` が失敗する](../docker/node25-corepack-not-bundled.md)）、`corepack enable` も使えない。`package.json` の `packageManager` と同じ版を `npm i -g` で入れた。

```sh
npm i -g pnpm@<pnpm-version>
nodenv rehash
pnpm -v
```

npm に「pnpm の `preinstall`・`postinstall` のスクリプトを実行しなかった」という警告（`npm warn install-scripts`）が出たが、`pnpm -v` は指定した版を返し、そのまま使えた。

## 更新できないときは、配布物を手で入れる

2026年10月に、nodejs.org の配布物を手で展開して入れた。`sudo` は要らない。

配布物とチェックサムを取ってきて、検証する。

```sh
v=<version>   # 例: 24.22.1
cd "$(mktemp -d)"
curl -fsSLO "https://nodejs.org/dist/v$v/node-v$v-linux-x64.tar.xz"
curl -fsSLO "https://nodejs.org/dist/v$v/SHASUMS256.txt"
grep " node-v$v-linux-x64.tar.xz\$" SHASUMS256.txt | sha256sum -c -
```

`OK` と出たら、nodenv のバージョンのディレクトリに展開する。

```sh
mkdir -p "$(nodenv root)/versions/$v"
tar -xJf "node-v$v-linux-x64.tar.xz" -C "$(nodenv root)/versions/$v" --strip-components=1
nodenv rehash
nodenv versions
```

- `--strip-components=1` で、配布物の一番上の `node-v<version>-linux-x64/` を外す。`versions/<version>/bin/node` になれば nodenv から使える。
- Node.js 24 では、corepack で入れた pnpm もこのまま動いた。25 以降は前の節のように pnpm を入れ直す。

## 一時的にしのぐ

入れる前に手元のほかのバージョンで動かしたいときは、環境変数で一時的に切り替える。

```sh
NODENV_VERSION=<installed-version> pnpm test
```

メジャーバージョンが同じなら、たいていはこれで動いた。ただし、そのバージョンに pnpm の shim がない（corepack を有効にしていない）と `pnpm` が見つからない。
