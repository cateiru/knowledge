# Terraform とプロバイダのバージョンを固定して、取得物をハッシュで照合する

2026年12月5日（UTC）、HashiCorp の GitHub の bot アカウントが乗っ取られ、いくつかのリポジトリの CI からリリースの署名鍵などが流出したおそれがあると報告された（[GMO Flatt Security の記事](https://blog.flatt.tech/entry/hashicorp_repo_compromise)、[HashiCorp の HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844)）。
正しく署名された偽のリリースが出回りうるため、新しく Terraform を使い始めるときに、次のように固定した（2026年12月）。

## 方針

- Terraform の CLI もプロバイダも、侵害より前に公開されたバージョンに、範囲ではなく 1 つのバージョンで固定する。
- 取得したものは、ハッシュで照合する。署名が正しいことは、本物であることの証明にならない（鍵が流出しているかもしれない）。
- 自動で上げない（Renovate・Dependabot・`terraform init -upgrade`）。

## 公開日を確かめる

プロバイダの公開日は Terraform Registry の API で分かる。

```sh
curl -sS https://registry.terraform.io/v1/providers/<namespace>/<name>/versions | jq -r '.versions[].version' | sort -V | tail
curl -sS https://registry.terraform.io/v1/providers/<namespace>/<name>/<version> | jq '{version, published_at}'
```

Terraform の CLI は releases の API で分かる。

```sh
curl -sS https://api.releases.hashicorp.com/v1/releases/terraform/<version> | jq '{version, timestamp_created}'
```

侵害の当日に公開されたものは、時刻が侵害の前でも避けた。

## versions.tf で 1 つに固定する

```hcl
terraform {
  required_version = "= <CLI のバージョン>"

  required_providers {
    cloudflare = {
      source  = "cloudflare/cloudflare"
      version = "= <プロバイダのバージョン>"
    }
  }
}
```

## ロックファイルに複数のプラットフォームのハッシュを入れる

`terraform init` だけでは、今のマシンのプラットフォームの `h1:` しか入らない。使う可能性のあるプラットフォームを指定して入れ、`.terraform.lock.hcl` をコミットする。

```sh
terraform providers lock -platform=linux_amd64 -platform=linux_arm64 -platform=darwin_amd64 -platform=darwin_arm64
```

`zh:` は、プロバイダの配布物の zip それぞれの SHA-256 で、`SHA256SUMS` の全行（manifest の JSON も含む）が入る。
レジストリとは別の経路として、プロバイダの GitHub のリリースの `SHA256SUMS` と突き合わせると、すべての zip の値が一致した。

```sh
gh release download v<version> -R <owner>/terraform-provider-<name> -p '*SHA256SUMS'
awk '{print "zh:"$1}' terraform-provider-<name>_<version>_SHA256SUMS | sort > github.txt
grep -o '"zh:[0-9a-f]*"' .terraform.lock.hcl | tr -d '"' | sort > lock.txt
diff github.txt lock.txt
```

以後の `init` は `-lockfile=readonly` を付け、ハッシュが合わなければ失敗させる。ロックファイルは消したり作り直したりしない。

```sh
terraform init -lockfile=readonly
```

## CI では setup-terraform を使わず、zip を SHA-256 で照合する

`hashicorp/setup-terraform` は HashiCorp のリポジトリのアクションなので使わず、公式の zip を取って、ワークフローに直書きした SHA-256 で照合する。

```yaml
env:
  TERRAFORM_VERSION: "<version>"
  TERRAFORM_SHA256: "<terraform_<version>_SHA256SUMS の linux_amd64 の値>"
steps:
  - uses: actions/checkout@<40 桁のコミットの SHA> # v<タグ>
    with:
      persist-credentials: false
  - name: Install Terraform
    run: |
      zip="terraform_${TERRAFORM_VERSION}_linux_amd64.zip"
      curl -sSfL -o "$RUNNER_TEMP/$zip" "https://releases.hashicorp.com/terraform/${TERRAFORM_VERSION}/${zip}"
      echo "${TERRAFORM_SHA256}  $RUNNER_TEMP/$zip" | sha256sum --check --strict
      mkdir -p "$RUNNER_TEMP/terraform-bin"
      unzip -q "$RUNNER_TEMP/$zip" terraform -d "$RUNNER_TEMP/terraform-bin"
      echo "$RUNNER_TEMP/terraform-bin" >> "$GITHUB_PATH"
```

SHA-256 の値は `SHA256SUMS` から取り、その `.sig` を HashiCorp の公開鍵（`https://www.hashicorp.com/.well-known/pgp-key.txt`）で検証して、署名の日時が侵害より前であることも確かめた。

```sh
export GNUPGHOME=$(mktemp -d)
gpg --import pgp-key.txt
gpg --verify terraform_<version>_SHA256SUMS.sig terraform_<version>_SHA256SUMS
```

クラウドのトークンを CI に置かないなら、CI では `fmt -check`・`init -backend=false -lockfile=readonly`・`validate` だけにし、plan・apply は手元で行う。CI に置くシークレットがなければ、仮に取得物がすり替わっても盗まれるものが少ない。

## Renovate で上げない

Renovate の `config:recommended` は Terraform の CLI・プロバイダ・ロックファイルも更新する。minor・patch の自動マージや `lockFileMaintenance` の自動マージを有効にしていると、そのままマージされてしまう。Terraform のマネージャーごと止める。

```json
{
  "terraform": {
    "enabled": false
  }
}
```

コミットの SHA で固定したアクションも、Renovate が SHA を上げる PR を作る。自動マージしたくなければ、そのワークフローだけ `automerge: false` にする。

```json
{
  "packageRules": [
    {
      "matchManagers": ["github-actions"],
      "matchFileNames": [".github/workflows/<ワークフロー>.yml"],
      "automerge": false
    }
  ]
}
```

## 手元の CLI

ディストリビューションのパッケージで入れているなら、更新で上がらないよう固定する（Arch Linux なら `/etc/pacman.conf` の `IgnorePkg`）。`required_version` を `=` で固定していれば、上がってしまったときは Terraform が動かなくなるので気づける。

## OpenTofu に移すとき

この攻撃は OpenTofu の配布には関係しないので、CLI を OpenTofu に替えるのも手。プロバイダは同じ GitHub のリリースを使うため、ロックファイルのハッシュは引き継げる（[Terraform で書いた設定を OpenTofu に移す](migrate-to-opentofu.md)）。
