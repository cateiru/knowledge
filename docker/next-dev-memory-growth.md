# 長く動かしっぱなしの next dev がメモリを食い尽くす

Docker コンテナで `next dev` を何日も動かしっぱなしにしていたら、ホストのメモリとスワップがほとんどなくなっていた。そのときの調べ方と対処をまとめる。

## 起きたこと

2026年11月に起きた。

- Next.js 16 の `next dev`（Cloudflare の workerd を子プロセスとして使う構成）を、Docker Compose のコンテナで7日間動かしっぱなしにしていた。
- `next-server` プロセスの RSS が約 8.2GiB、スワップが約 1.7GiB になっていた。過去の最大値（`VmHWM`）は約 9.4GiB だった。
- ホストは物理メモリ 15GiB のうち 11GiB を使い、スワップは 4GiB のうち 3.9GiB を使っていた。
- コンテナにはメモリの上限を付けていなかった（`docker inspect` で `Memory` が `0`）。そのため、ホストのメモリをいくらでも使えた。

dev サーバーは、コンパイル結果や HMR のためのデータをメモリにためていく。長く動かすほどメモリが増えるのはそのためだと考えている（原因までは突き止めていない）。

## 調べ方

まずホスト全体の使用量を見る。

```sh
free -h
```

`used` と `Swap` の使用量が多く、`buff/cache` が少なければ、キャッシュではなくプロセスがメモリを使っている。

次に、RSS（実際に使っている物理メモリ）の多い順にプロセスを並べる。

```sh
ps -eo pid,rss,comm --sort=-rss | head -20
```

目立つプロセスがあれば、スワップに出ている量や過去の最大値も見る。

```sh
grep -E 'VmRSS|VmSwap|VmHWM' /proc/<pid>/status
ps -o pid,ppid,etime,lstart,args -p <pid>
```

`etime` を見ると、どのくらいの間動いているかがわかる。

そのプロセスがどのコンテナのものかは、cgroup かプロセスの親子関係から調べる。

```sh
cat /proc/<pid>/cgroup
pstree -ps <pid>
```

cgroup に `docker-<コンテナ ID>.scope` が出ていれば、そのコンテナのプロセス。親をたどって `containerd-shim` があるかでも判断できる。

最後に、コンテナ単位の使用量と設定を確かめる。

```sh
docker stats --no-stream --format '{{.Name}} {{.MemUsage}}'
docker inspect <container> --format '{{.Config.Cmd}} {{.HostConfig.Memory}}'
```

`HostConfig.Memory` が `0` なら、メモリの上限がない。

### htop に next-server が何行も出るのはスレッド

htop は初期設定でスレッドも 1 行ずつ出すので、`next-server` が何行も並ぶ。スレッドは同じメモリを共有していて、どの行にも同じ RSS が出る。行の RSS を足しても使用量にはならない。スレッドの行を隠すには `H`（Shift+h）を押す。

2026年12月に調べたときは、`next-server` の 1 プロセスに 19 のスレッドがあった。

```sh
for t in /proc/<pid>/task/*; do cat $t/comm; done | sort | uniq -c | sort -rn
```

| スレッド名 | 数 | 役割 |
| --- | --- | --- |
| `tokio-rt-worker` | 5 | Turbopack（Rust）の非同期ランタイム |
| `libuv-worker` | 4 | Node.js のスレッドプール（ファイルの読み書きなど） |
| `V8Worker` | 4 | V8 の GC やコンパイルを裏で動かすスレッド |
| `WorkerThread` | 2 | Node.js の worker_threads |
| `notify-rs inotify` | 1 | HMR のためのファイルの監視 |

別のプロセスとして動いている子もある。どれも `next dev` の一部なので、止めるならコンテナごと止める。

```sh
ps -o pid,ppid,etime,rss,nlwp,args --ppid <pid>
```

- esbuild のサービス
- workerd（Cloudflare のランタイム）
- Turbopack の PostCSS の変換を受け持つ node（2 つ）

## 対処

コンテナを再起動すると、メモリはすぐに戻る。

```sh
docker restart <container>
```

実際にこれで、コンテナのメモリは 8.25GiB から 764MiB に下がった。ホストで使えるメモリも 4.4GiB から 12GiB に増えた。スワップに出ていた分はすぐには戻らないが、必要になったときに少しずつ戻るので放っておいてよい。

再起動すると dev サーバーが止まるので、作業中の画面は読み込み直しになる。データは消えない。

### 再起動の直後は、かえって増える

2026年11月にもう一度再起動したときは、すぐには下がらなかった。5日間動かしていたコンテナ（約 5GiB）を再起動すると、最初のページを開いてから数分のあいだ、`next-server` が約 9GiB まで増え、CPU も 380% ほど使った。ホストで使えるメモリは 1.5GiB まで減った。

ログに `✓ Finished writing to filesystem cache` が出たあと、コンテナは約 2.2GiB に下がり、ホストで使えるメモリは 4.7GiB から 8.3GiB に増えた。Turbopack が最初のコンパイルでファイルシステムのキャッシュ（`.next/dev`、このときは 5.5GiB）を読み書きしているあいだ、一時的にメモリを多く使うのだと考えている（原因までは確かめていない）。

- 再起動の直後に `docker stats` を見て「増えた」と判断しない。ログでキャッシュの書き込みが終わるまで待ってから比べる。
- ホストのメモリに余裕がないときは、この一時的な増え方でスワップがさらに埋まる。ほかの重いプロセスを先に止めるか、空いているときに再起動する。

```sh
docker logs --since 5m <container> 2>&1 | grep -E 'Compiled|filesystem cache'
docker stats --no-stream --format '{{.Name}} {{.MemUsage}} {{.CPUPerc}}' <container>
```

最初のコンパイル中に開いたページは、`Module not found` の 500 を返すことがあった。コンパイルが終わってから開き直すと 200 になった。

## 再発を防ぐ

ここからは試していない案。

- Compose のサービスにメモリの上限を付ける。上限を超えるとコンテナは OOM で止まるが、ホスト全体が重くなることはなくなる。

  ```yaml
  services:
    app:
      mem_limit: 4g
  ```

- 使わないときは `docker compose stop` で止めておく。
- 何日も動かし続ける場合は、ときどき `docker stats` で使用量を確かめる。
