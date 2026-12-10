# メモリを空ける（tmpfs の `/tmp` が RAM とスワップを使っていた）

Arch Linux で空きメモリが減り、zram のスワップもほぼ埋まっていたときに、原因を調べて片付けたメモ（2026年12月）。

## 状況

- `free -h` で available が 6.9Gi、zram のスワップは 4.0Gi のうち 3.5Gi を使っていた。
- RSS の大きいプロセスを並べても、スワップの使用量を説明できなかった。各プロセスの `VmSwap` を足しても 0.5GB に届かなかった。

```sh
free -h
ps -eo pid,rss,comm --sort=-rss | head -20
swapon --show
```

zram のスワップは、追い出したページを RAM の中に圧縮して置く。スワップが埋まっていることも、RAM を使っていることになる。

## 原因: tmpfs の `/tmp` に置かれたファイル

`/tmp` が tmpfs だと、置いたファイルは RAM を使い、あふれた分はスワップに追い出される。tmpfs のページはどのプロセスの `VmSwap` にも数えられないので、プロセスを見ても見つからない。`free` では `shared` の列に入る。

```sh
df -h -t tmpfs
du -sh /tmp/* /tmp/.[!.]* 2>/dev/null | sort -rh | head -15
```

このときは `/tmp` が 3.9G を使っていて、大きいものは次のとおりだった。

| 場所 | 大きさ | 中身 |
| --- | --- | --- |
| `/tmp/.pnpm-store` | 2.0G | pnpm のパッケージストア |
| AI エージェントの作業用ディレクトリ | 1.3G | 一時的に clone したリポジトリなど |
| `/tmp/<profile>` | 合わせて約 0.6G | ブラウザーの自動操作のために作ったプロファイル |

### pnpm のストアが `/tmp` に作られる

`/tmp` の下のプロジェクトで `pnpm install` すると、ストアはホームの下ではなく `/tmp/.pnpm-store` に作られる。どこが使われるかは `pnpm store path` で確かめられる。

```sh
cd /tmp/<dir> && pnpm store path   # /tmp/.pnpm-store/v11
cd ~ && pnpm store path            # ~/.local/share/pnpm/store/v11
```

pnpm はストアから `node_modules` へハードリンクを張るので、ハードリンクを張れる同じファイルシステムの中にストアを置くためだと考えられる。作業用のリポジトリを `/tmp` に clone して install するたびに、このストアが RAM の上で大きくなる。

## 対処

### 使われていない一時ファイルを消す

消す前に、それを参照するプロセスがないことと、最後に変更された日時を確かめる。

```sh
pgrep -af "/tmp/<dir>"
stat -c '%y' /tmp/<dir>
```

pnpm のストアはキャッシュなので、消しても次の install でダウンロードし直されるだけで済む。

```sh
rm -rf /tmp/.pnpm-store
```

既存の `node_modules` のファイルがストアからのハードリンクなら、ストアを消してもリンクが残る限りファイルは消えない。その分の RAM は空かない代わりに、`node_modules` も壊れない（仕組みからの推測で、試してはいない）。

ストアとキャッシュ（`/tmp/node-compile-cache`）を消した結果は次のとおり。

| 項目 | 前 | 後 |
| --- | --- | --- |
| available | 6.9Gi | 11Gi |
| shared | 1.2Gi | 548Mi |
| スワップの使用量 | 3.5Gi | 2.3Gi |

消したのは約 2G で、そのうち RAM に残っていた分が `shared` から、追い出されていた分がスワップから減った。

ほかのセッションの作業用ディレクトリやブラウザーのプロファイルは、まだ使うかもしれないので消さずに残した。`/tmp` が tmpfs なら、どれも再起動すれば消える。

### 動かしっぱなしの開発サーバーを止める

1日以上動かしっぱなしだった `wrangler dev`（`pnpm` のスクリプトからバックグラウンドで起動したもの）が、node と workerd で約 500MB を使っていた。

まず親から子までの PID を確かめる。

```sh
pgrep -af "wrangler dev"
```

PID を指定して止めたときの様子は次のとおり。

- `kill <pid>...`（SIGTERM）では、10 秒ほど待っても終わらなかった。
- `kill -INT <pid>...`（Ctrl+C と同じ SIGINT）でも、5 秒待っても終わらなかった。
- `kill -KILL <pid>...` で終わった。

なぜ SIGTERM と SIGINT で終わらなかったのかは調べていない。

止めたあと、子の workerd が `Z`（ゾンビ）で残ったが、少しあとに確かめると消えていた。親が消えると、ゾンビは init などの親に引き取られて回収される。ゾンビはプロセス表の 1 行を残しているだけで、メモリはほとんど使わない。

```sh
ps -o pid,ppid,stat,comm -p <pid>...
ss -ltnp | grep ':<port> '   # ポートが空いたかを確かめる
```

## ほかに大きかったもの

Android のエミュレーター（`qemu-system-x86_64`）は 1 台で約 3.4GB を使っていた。使っていないときは閉じておくと空きが大きく増える。
