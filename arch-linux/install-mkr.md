# Mackerel の CLI (mkr) を入れる

[mkr](https://mackerel.io/ja/docs/entry/advanced/cli) は公式リポジトリにないので、`go install` で入れる。2026年12月に試した。

## 手順

```sh
go install github.com/mackerelio/mkr@latest
mkr --version
```

- 公式ドキュメントに載っている方法で、sudo は要らない。
- `~/go/bin`（`go env GOPATH` の下の `bin`）に PATH を通しておく。
- pacman では管理されないので、`yay -Syu` では更新されない。更新するときは同じコマンドをもう一度実行する。
- 消すときは `rm ~/go/bin/mkr` を実行する。

## AUR の mkr を選ばなかった理由

AUR にも `mkr` があり、`yay -S mkr` で入れられるはず（実際には入れていない）。ただし 2026年12月の時点で次の差があった。

- AUR は 0.63.0 で、1年ほど更新されていない。最新は 0.68.0。
- ログを検索する `mkr logs` は 0.67.0 で追加されたので、AUR の版にはない。
- `mkr alerts list` で複数のサービスを指定するとアラートが漏れる不具合は、0.66.0 で直っている。

AUR の版が最新に近いかどうかは、入れる前に次のように比べられる。

```sh
curl -s https://aur.archlinux.org/rpc/v5/info/mkr | jq -r '.results[] | .Version, (.LastModified | todate)'
gh api repos/mackerelio/mkr/releases/latest --jq '.tag_name, .published_at'
```

## 注意: 両方入れると PATH の順番で決まる

`~/go/bin` が `/usr/bin` より前にあると、あとから AUR の版を入れても `go install` の版が使われる。AUR の版に切り替えるときは、先に `~/go/bin/mkr` を消す。どちらが使われるかは `command -v mkr` で確かめる。

## API キー

mkr は、既定で `/etc/mackerel-agent/mackerel-agent.conf` の `apikey` を読む。このファイルがあれば、ほかの設定なしで使えた。

- 設定ファイルが別の場所にあるときは、`mkr --conf /path/to/mackerel-agent.conf <command>` のように指定する。
- mackerel-agent を入れていないマシンでは、環境変数 `MACKEREL_APIKEY` で渡す。

API キーが通るかどうかは、読み取りだけの `mkr org` で確かめられる。
