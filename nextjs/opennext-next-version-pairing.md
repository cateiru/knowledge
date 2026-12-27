# Next.js と @opennextjs/cloudflare は一緒に上げる

Cloudflare Workers で Next.js を動かすのに `@opennextjs/cloudflare`（OpenNext）を使っていると、Next.js だけを上げたときに本番が全ページ 500 になることがある。2026年10月に、Next.js 16.4.0 で起きた。

## 何が起きたか

Next.js を 16.3 系から 16.4.0 に上げると、本番で次のエラーが出て全ページが 500 になった。

```text
Unexpected loadManifest(/.next/server/preview-props.json)
```

いったん 16.3 系に戻した。OpenNext 1.20.12 でこのエラーは直っていて、Next.js 16.4.2 と一緒に上げると手元のビルドでは動いた。OpenNext 1.20.12 の `peerDependencies` は `next >=16.4.1` になっている。

## 注意

- Renovate は Next.js と OpenNext の更新を別々の PR にする。片方だけマージすると壊れるので、1 つの PR にまとめて上げる（Renovate の設定で同じグループにしておくとよい）。
- 上げる前に、手元で OpenNext のビルド（`opennextjs-cloudflare build` を呼ぶスクリプト）と `wrangler dev` を動かし、ページが 200 を返すことを確かめた。`next dev` だけでは Workers の上の挙動を確かめられない。
- OpenNext の `peerDependencies` に書かれた Next.js の範囲を、上げる前に確認する。

```sh
npm view @opennextjs/cloudflare@<version> peerDependencies
```

## 別々の PR のまま、順番を決めて上げる

2026年12月に、Next.js 16.5.1 と OpenNext 1.20.20 の組から、Next.js 16.5.3 と OpenNext 1.21.2 に上げる 2 本の PR を確かめた。`peerDependencies` を見ると、どちらを先にマージしてよいかが決まる。

- OpenNext 1.20.20 は `next >=16.4.5` なので、Next.js だけを先に上げても範囲に入る。
- OpenNext 1.21.2 は `next >=16.5.2` なので、OpenNext だけを先に上げると範囲から外れる。

この場合は Next.js を先、OpenNext を後にする。先にマージした時点でもデプロイされるため、「Next.js だけを上げた状態」と「両方を上げた状態」のそれぞれを `git worktree` でビルドし、`wrangler dev` で画面・ログイン・保存を確かめた。どちらも動いた。

2 本とも `pnpm-lock.yaml` の近い行を変えるので、片方をマージするともう片方は衝突する。Renovate が作り直すのを待ってからマージする。

## wrangler dev で、手元のビルドにない JS が 404 になる

同じ確認で、ログインの直後にだけ `/_next/static/chunks/*.js` が 5 個 404 になった。更新で壊れたように見えたが、原因は違った。

- 404 になったファイル名は、手元の `.next` にも `.open-next` にもなかった。本番の同じパスを開くと 200 だった。
- `wrangler dev` は、`wrangler.toml` の `routes` に本番のドメインがあると、リクエストの Host をそのドメインとして Worker に渡す。
- Next.js は、Server Action の中で `redirect()` すると、移動先のページをサーバーの中から取りに行く。その宛先が本番のドメインになり、本番のページの中身（本番の JS のファイル名）が返ってきた。宛先は直接は見ておらず、上の 2 つの事実からの判断。

画面の表示には影響がなかった。気を付ける点は次のとおり。

- 404 の JS を見つけたら、まず手元のビルドの成果物にその名前があるかを調べる。なければ、更新による不具合ではない。
- 手元の確認のつもりでも、本番へリクエストが飛ぶ。避けたいときは、`wrangler dev --host` などで Host を変えられるかを確かめる（今回は試していない）。
