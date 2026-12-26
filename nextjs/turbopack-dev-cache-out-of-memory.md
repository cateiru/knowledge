# next dev が、何も開いていないのにメモリを使い切って落ちる

Next.js 16.5 の `next dev`（Turbopack、Docker の中）が、起動して最初のページを返した後、何もしていないのにメモリを毎秒 0.5〜1 GiB ずつ増やし、10 GiB を超えて止められた。2026年12月に起きて、`.next/dev` を作り直すと直った。

```text
⨯ The Next.js dev server process exited unexpectedly due to signal SIGKILL. This can happen when the system runs out of memory.
```

## 切り分け

変更したコードのせいか、開発用のキャッシュのせいかを、キャッシュを消さずに横へ退避して見分けた。

```sh
# next dev を止めてから
mv .next/dev .next/dev-old
```

退避した後に起動し直すと、同じコードのままメモリは約 1.1 GiB で落ち着いた。退避したキャッシュは 4.1 GiB あった。壊れたのか、大きくなりすぎたのかは調べていない。確かめ終わったら、退避したものは消してよい（作り直されるだけのもの）。

コンテナで動かしているときは、`docker stats` で見張りながら起動し、増え続けたら止めると、PC 全体を巻き込まずに済む。

```sh
docker stats --no-stream --format '{{.MemUsage}}' <container>
```
