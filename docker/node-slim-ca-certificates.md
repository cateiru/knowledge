# node の slim イメージで wrangler dev（workerd）が起動しない

`node:<version>-slim` のイメージで Next.js（OpenNext）の開発サーバーを動かしていたところ、wrangler を上げたら全ページが 500 になった。2026年11月、wrangler 4.151 から 4.156 に上げたときに起きた。

## 症状

workerd が次のメッセージを出して起動に失敗し、Cloudflare のコンテキストを取る処理（`getCloudflareContext`）がエラーになる。

```text
No CA certificates were loaded from the system
```

## 原因

slim イメージには `ca-certificates` が入っていない。新しい workerd はシステムの CA 証明書を読みにいき、見つからないと起動しない。

## 対処

動いているコンテナに入れて再起動すれば直る。

```sh
docker exec <container> sh -c 'apt-get update -qq && apt-get install -y -qq ca-certificates'
docker restart <container>
```

開発サーバーがコンテナの主なプロセスだと、起動に失敗した時点でコンテナも止まり、`docker exec` が使えない。このときは、止まったままのコンテナにホストの証明書をコピーする（2026年12月に確かめた）。slim イメージには `/etc/ssl/certs` もなく、ファイルだけの `docker cp` は失敗するため、ディレクトリごとコピーする。

```sh
mkdir -p /path/to/work/ssl/certs
cp -L /etc/ssl/certs/ca-certificates.crt /path/to/work/ssl/certs/
docker cp /path/to/work/ssl <container>:/etc/
docker start <container>
```

`docker compose up` は、設定やイメージが変わっているとコンテナを作り直すため、手で入れた証明書が消える。続きから動かすだけなら `docker start` を使う。

ただし、これは動いているコンテナに入れただけなので、イメージを作り直すと再発する。恒久的には Dockerfile に入れておく。

```dockerfile
RUN apt-get update \
  && apt-get install -y --no-install-recommends ca-certificates \
  && rm -rf /var/lib/apt/lists/*
```
