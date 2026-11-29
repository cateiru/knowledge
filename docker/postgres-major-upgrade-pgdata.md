# postgres イメージのメジャーバージョンを上げると、volume のデータが使われなくなる

ローカル開発用の Docker Compose で、PostgreSQL のイメージを `postgres:18-alpine` から `postgres:19-alpine` に上げるときの注意。2026年11月に確かめた。

## 何が起きるか

PostgreSQL 18 以降の公式イメージは、データの置き場所（`PGDATA`）がメジャーバージョンごとに分かれている。

```sh
docker run --rm postgres:18-alpine sh -c 'echo $PGDATA'
# /var/lib/postgresql/18/docker
docker run --rm postgres:19-alpine sh -c 'echo $PGDATA'
# /var/lib/postgresql/19/docker
```

推奨どおり volume を `/var/lib/postgresql` にマウントしていると、19 のイメージは 18 のデータ（`18/docker`）を読まず、`19/docker` に新しいクラスタを作って空の DB で起動するはずだ。18 のデータは volume に残るが、使われない。既存の volume のまま 19 を起動して空になることまでは試していない。

```yaml
services:
  db:
    image: postgres:19-alpine
    volumes:
      - db-data:/var/lib/postgresql
```

## 対処

ローカル開発のデータなら、マイグレーションと seed をやり直す。残したいデータがあるときは、上げる前に `pg_dump` で書き出しておき、上げたあとに戻す（この手順は今回は試していない）。

```sh
docker compose exec db pg_dump -U <user> <db> > /path/to/dump.sql
# イメージを上げて起動したあと
docker compose exec -T db psql -U <user> <db> < /path/to/dump.sql
```

Renovate がイメージを上げる PR を出したときは、CI が通っていてもローカルの DB が空になることを、マージのときにメモしておくとよい。
