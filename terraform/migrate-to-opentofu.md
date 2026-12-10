# Terraform で書いた設定を OpenTofu に移す（ロックファイルを引き継ぐ）

2026年12月に、Terraform 1.15 で作った Cloudflare の設定（プロバイダ `cloudflare/cloudflare` v5、apply 前）を OpenTofu 1.13 に移したときに確かめたこと。
`.tf` のファイル名・`terraform.tfvars`・`.terraform.lock.hcl`・`terraform.tfstate` は、OpenTofu もそのままの名前で読むので、ファイルの改名はいらない。

## ロックファイルのプロバイダのアドレスを書き換える

`source = "cloudflare/cloudflare"` のような短い書き方は、Terraform では `registry.terraform.io/...`、OpenTofu では `registry.opentofu.org/...` を指す。
そのままだと、ロックファイルに OpenTofu のレジストリのエントリがないため、`tofu init -lockfile=readonly` が通らない。
ロックファイルの `provider` のアドレスを書き換える（先頭のコメントも `tofu init` にしておく）。

```hcl
# This file is maintained automatically by "tofu init".
# Manual edits may be lost in future updates.

provider "registry.opentofu.org/<namespace>/<name>" {
  ...
}
```

ハッシュは引き継げる。OpenTofu のレジストリは、プロバイダの GitHub のリリースの zip をそのまま配っている。download の API の `download_url` が GitHub のリリースを指していて、`shasum` もロックファイルの `zh:` と一致した。

```sh
curl -sSf https://registry.opentofu.org/v1/providers/<namespace>/<name>/<version>/download/linux/amd64 \
  | jq '{download_url, shasum}'
```

ロックファイルを消して作り直す必要はない。バージョンを固定してハッシュで照合している場合は、作り直すと照合した意味がなくなるので、アドレスだけを変える。

## 「Provider lock file not updated」の警告が出る

アドレスを書き換えただけだと、`tofu init -lockfile=readonly` は成功するが、次の警告が出た（同じロックファイルで Terraform では出なかった）。

```text
Warning: Provider lock file not updated

Changes to the provider selections were detected, but not saved in the
.terraform.lock.hcl file. To record these selections, run "tofu init"
without the "-lockfile=readonly" flag.
```

原因は `h1:` の数。OpenTofu のレジストリの download の API は、`packages` にプロバイダの全プラットフォームの `zh:` と `h1:` を返し、OpenTofu 1.13 はそれをすべてロックファイルに記録する。
`terraform providers lock -platform=...` で 4 つのプラットフォーム（linux・darwin × amd64・arm64）だけを入れていたので、FreeBSD・Windows の `h1:` が足りなかった。

```sh
curl -sSf https://registry.opentofu.org/v1/providers/<namespace>/<name>/<version>/download/linux/amd64 \
  | jq '.packages'
```

Git に入っているファイルだけを別のディレクトリに写して `-lockfile=readonly` なしで `tofu init -backend=false` すると、足される行が分かる。足されたのは `h1:` だけで、`zh:` は変わらなかった。

```sh
git archive HEAD <dir> | tar -x -C /path/to/tmp
cd /path/to/tmp/<dir>
tofu init -backend=false
diff -u /path/to/repo/<dir>/.terraform.lock.hcl .terraform.lock.hcl
```

足された `h1:` をそのまま受け入れず、GitHub のリリースの zip から計算して照合した。`h1:` は Go の `golang.org/x/mod/sumdb/dirhash` の `Hash1` で、zip の中のファイルを名前順に並べ、「SHA-256 の 16 進数・空白 2 つ・ファイル名・改行」の行をつないだ文字列の SHA-256 を base64 にしたもの。

```python
# h1.py: zip から h1: を計算する
import base64, hashlib, sys, zipfile

for path in sys.argv[1:]:
    with zipfile.ZipFile(path) as z:
        names = sorted(i.filename for i in z.infolist() if not i.is_dir())
        summary = "".join(f"{hashlib.sha256(z.read(n)).hexdigest()}  {n}\n" for n in names)
    digest = hashlib.sha256(summary.encode()).digest()
    print(path, "h1:" + base64.b64encode(digest).decode())
```

```sh
gh release download v<version> -R <owner>/terraform-provider-<name> -p '*.zip' -p '*SHA256SUMS'
sha256sum --check --ignore-missing terraform-provider-<name>_<version>_SHA256SUMS
python3 -I /path/to/h1.py terraform-provider-<name>_<version>_*.zip
```

8 つのプラットフォームの値がすべて、ロックファイル（OpenTofu が足したもの）と一致した。一致を確かめてから、足された行をコミットすると警告が消えた。

Python を使わずに、OpenTofu に計算させることもできる。GitHub から落とした zip をファイルシステムのミラーの形に置き、空のディレクトリで `tofu providers lock -fs-mirror` を実行すると、その zip から計算した `h1:` だけのロックファイルができる（2026年12月、auth0/auth0 の 13 個の zip で、レジストリが返した `h1:` とすべて一致した）。

```sh
mkdir -p mirror/registry.opentofu.org/<owner>/<name>
cp terraform-provider-<name>_<version>_*.zip mirror/registry.opentofu.org/<owner>/<name>/
# required_providers だけを書いた main.tf を置いた、ロックファイルのないディレクトリで実行する
tofu providers lock -fs-mirror=/path/to/mirror -platform=linux_amd64 -platform=darwin_arm64
grep -o 'h1:[^"]*' .terraform.lock.hcl | sort > from-zips.txt
grep -o 'h1:[^"]*' /path/to/repo/<dir>/.terraform.lock.hcl | sort > lock.txt
comm -23 from-zips.txt lock.txt
```

`-platform` は、落とした zip のプラットフォームをすべて並べる。`comm -23` で何も出なければ、zip から計算した値がすべてロックファイルにある。

署名の鍵も、別の経路で確かめられる。`tofu init` は `Installed <owner>/<name> v<version> (signed, key ID <key-id>)` と鍵の ID を出す。Terraform Registry の download の API が返す鍵の ID と比べると、同じだった。

```sh
curl -s https://registry.terraform.io/v1/providers/<owner>/<name>/<version>/download/linux/amd64 | jq -r '.signing_keys.gpg_public_keys[].key_id'
curl -s https://registry.opentofu.org/v1/providers/<owner>/<name>/<version>/download/linux/amd64 | jq -r '.signing_keys.gpg_public_keys[].key_id'
```

## Terraform の CLI を締め出す

`required_version` は、OpenTofu では OpenTofu のバージョンとして比べられる。`~> 1.13` のような範囲にすると、Terraform 1.15 もこの条件を満たしてしまう。
それでも、ロックファイルに `registry.opentofu.org` のエントリしかなければ、Terraform の `init -lockfile=readonly` は Terraform Registry のエントリがないので失敗した。

```text
Error: Provider dependency changes detected

Changes to the required provider dependencies were detected, but the lock
file is read-only.
```

`init` を必ず `-lockfile=readonly` で行う運用なら、これで間違って Terraform で動かすことはない。

## plan の差分が Terraform と違うことがある

`sensitive = true` の変数を使った属性は、Terraform 1.15 では取り込み（import）の plan で「機密の印が付くだけ」の更新（`~ ... = (sensitive value)`、値は同じ）として出ていた。
同じ設定・同じアカウントで、OpenTofu 1.13 の plan ではこの差分が出ず、取り込みだけ（`0 to change`）になった。
移したあとは、もう一度 plan して差分の件数を確かめ直す。

`check` ブロックの中にデータソースがあると、OpenTofu 1.13 では取り込みのあとで変更がなくても、plan が `No changes.` にならなかった。
そのデータソースが毎回「apply のときに読む」（`will be read during apply`、`config will be reloaded to verify a check block`）と表示され、
表示は `Plan: 0 to add, 0 to change, 0 to destroy.` になる。plan の時点でもデータソースは読まれていて（`Read complete`）、
`check` の確認も働いている。「変更がないことを確かめる」手順を書くときは、`No changes.` ではなくこの表示を基準にする。

## CI で OpenTofu を入れる

公式の `opentofu/setup-opentofu` の v2 には `checksums` の入力があり、自分で書いた SHA-256 で zip を照合できる（合わなければ展開の前に失敗する）。Terraform のときに `hashicorp/setup-terraform` を避けて zip を手で照合していたのと同じことが、アクションだけでできる。
`checksums` を渡さなくても、リリースの `SHA256SUMS` の値で照合する（取れなければ警告だけで続ける）。

```yaml
env:
  TOFU_VERSION: "<version>"
  TOFU_SHA256: "<tofu_<version>_SHA256SUMS の linux_amd64.zip の値>"
steps:
  - uses: opentofu/setup-opentofu@<40 桁のコミットの SHA> # v<タグ>
    with:
      tofu_version: ${{ env.TOFU_VERSION }}
      checksums: ${{ env.TOFU_SHA256 }}
      tofu_wrapper: false
```

- バージョンの一覧は GitHub の API ではなく `https://get.opentofu.org/tofu/api.json` から取るので、`github_token` を渡さなくても API の回数制限にかからない（v2.0.2 の実装で確認）
- `tofu_wrapper` は既定で `true` で、`tofu` を出力を取り込むラッパーで包む。出力を後のステップで使わないなら `false` にする

`SHA256SUMS` の署名（`.gpgsig`）は、OpenTofu の公開鍵（`https://get.opentofu.org/opentofu.asc`、フィンガープリント `E3E6 E43D 84CB 852E ADB0 051D 0C0A F313 E5FD 9F80`）で確かめられる。手元の鍵束を汚さないよう、一時的な `GNUPGHOME` を使う。

```sh
export GNUPGHOME=$(mktemp -d)
curl -sSfL -o opentofu.asc https://get.opentofu.org/opentofu.asc
gpg --import opentofu.asc
gpg --verify tofu_<version>_SHA256SUMS.gpgsig tofu_<version>_SHA256SUMS
```

`TF_IN_AUTOMATION` などの `TF_` の環境変数は、OpenTofu でもそのまま効く。

## バージョンの固定の考え方

2026年12月の HashiCorp の GitHub リポジトリへの攻撃（[Terraform とプロバイダのバージョンを固定する](pin-versions-supply-chain.md)）は、OpenTofu のリポジトリ・配布には関係しない。そこで OpenTofu 本体は `required_version = "~> 1.13"` の範囲にし、手元はディストリビューションのパッケージの更新に任せた（Arch Linux の `extra` に `opentofu` がある）。CI だけは結果が変わらないよう 1 つのバージョンを SHA-256 で照合して使う。
プロバイダは同じ GitHub のリリースを使うので、移したあとも 1 つのバージョンに固定したままにした。
