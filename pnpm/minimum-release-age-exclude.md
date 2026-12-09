# pnpm の minimumReleaseAge に、公開直後のパッケージだけ例外を作る

`pnpm-workspace.yaml` の `minimumReleaseAge` で「公開から一定の時間が経ったバージョンしか入れない」と決めているリポジトリで、
公開から 1 日のパッケージ（2026年12月の `cf` 1.0.0 とその依存）をどうしても入れる必要があったときのメモ。

## 何が起きるか

`pnpm add` も `pnpm dlx` も、次のエラーで止まる。依存の中に 1 つでも若いバージョンがあると止まり、エラーにその一覧が出る。

```text
Error: ERR_PNPM_NO_MATURE_MATCHING_VERSION
  ╰─▶ 12 versions do not meet the minimumReleaseAge constraint:
        <pkg>@<version> was published at <日時>, within the minimumReleaseAge cutoff (<日時>)
```

`pnpm dlx` もリポジトリの `pnpm-workspace.yaml` を読むので、リポジトリの中で試しに動かすだけでも止まる。

## 例外の作り方

サプライチェーンの対策を弱めることになるので、ゆるめる前にリポジトリの持ち主に確かめる。
選択肢は、例外を作る・成熟するのを待つ・古いバージョン（RC など）で済ませる、のどれか。

例外を作るときは、`minimumReleaseAge` の値を下げずに、`minimumReleaseAgeExclude` にバージョンを固定して足す。
バージョンを固定しておけば、そのパッケージの次の若いバージョンは引き続き止められる。

```yaml
minimumReleaseAge: 4320
minimumReleaseAgeExclude:
  # <理由>（<issue の番号>）
  - <pkg>@<version>
  - "@<scope>/<pkg>@<version>"
```

- `@` で始まるスコープ付きの名前は、YAML ではクォートで囲む。
- エラーの一覧は、そのとき解決しようとした分しか出ない。足して入れ直すと、別の依存が新しく引っかかることがある。
  今回も `cf` だけを入れた 1 回目に 12 個、`@cloudflare/vite-plugin` も入れた 2 回目にさらに 2 個（同じパッケージの新しいパッチ）が出た。
- エラーの一覧には、ほかの OS 向けのバイナリのパッケージ（`@cloudflare/workerd-darwin-arm64` など）も含まれていた。
  手元の OS の分だけでなく、一覧に出たものはすべて足す。

## 足しすぎ・足りなさを確かめる

依存を整理したあと（今回は wrangler を外した）、例外のうちロックファイルにもう出てこないものは消す。
ロックファイルにあるかは、そのまま grep すればよい。

```sh
grep -cE "^  '?<pkg>@<version>(\(|'|:)" pnpm-lock.yaml
```

ロックファイルがあると解決が飛ばされるので、例外が足りているかは確かめられない。
`package.json` と `pnpm-workspace.yaml` だけを空のディレクトリに写して、ロックファイルなしで解決させると確かめられる。

```sh
mkdir /path/to/resolve-test
cp package.json pnpm-workspace.yaml /path/to/resolve-test/
cd /path/to/resolve-test
pnpm install --lockfile-only
```

これが通れば、例外は足りている。

pnpm 12 の `pnpm install --frozen-lockfile` も、解決はしないものの「Verifying lockfile against supply-chain policies」として
ロックファイルを照合する（Workers Builds のログで見た）。例外を足したロックファイルは、この照合もそのまま通った。

## あとで消す

例外のバージョンは、公開から `minimumReleaseAge` の時間が経てば例外がなくても入る。
そのころに消すと、何のための例外だったか分からない行が残らない。
