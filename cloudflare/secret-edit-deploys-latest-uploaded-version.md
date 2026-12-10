# ダッシュボードでシークレットを変えると、プレビューのコードが本番に出ることがある

Workers Builds でプレビュー（main 以外のブランチ）もビルドしている Worker で、ダッシュボードからシークレットを追加・変更したところ、プレビューのコードが本番にデプロイされた。2026年10月に起きた。

## 何が起きたか

- Workers Builds の非本番ブランチのビルドは、本番と同じ Worker に新しい version を upload する（デプロイはしない）。
- ダッシュボードでシークレットを編集すると、新しい version が作られてそのままデプロイされる。このとき元になるのは「いまデプロイされている version」ではなく、「最後に upload された version」のコードだった。
- そのため、本番で問題を直してデプロイしたあとでシークレットを編集したら、依存を上げたプレビューのブランチ（Renovate の PR）のコードが本番に出て、全ページが 500 に戻った。

## 確かめ方

本番で動いている version のコードがどのビルドのものかは、スクリプトの etag で比べられる。

```sh
wrangler deployments list
wrangler versions view <version-id> --json
```

`--json` の出力の `.resources.script.etag` を、main のビルドで upload された version の etag と比べる。違っていれば、ほかのブランチのコードが出ている。

## シークレットを消した版が、デプロイされずに残ることがある

2026年12月、ダッシュボードからシークレットを削除したところ、削除の版（注記は「シークレット バインディング
<名前> を削除しました」）は作られたが、デプロイの一覧には出てこず、本番は削除前の版のままだった。

その数分後に main のビルドが `wrangler deploy` で新しい版を出すと、その版は直前の版（削除の版）の
シークレットを引き継いでいて、ここで初めて本番からシークレットが消えた。

シークレットを変えたあとは、`deployments`（本番に出ている版）と `versions`（作られた版）の両方を見る。
`versions` だけを見て「消えた」と判断すると、実際には本番に残っていることがある。

```sh
cf workers deployments list --worker <Worker 名>
cf workers versions list --worker-id <Worker 名>
cf workers secrets list --worker <Worker 名>   # 最新の版のシークレットの名前（本番とは限らない）
```

## 版の番号で、元にした版を確かめる

`cf workers versions get` の出力には etag が出なかったが、版には連番（`number`）が付く。
シークレットを変えた版の番号が、本番に出ていた版の番号の次なら、その間にプレビューの upload はなく、
元にしたのは本番の版だとわかる。シークレットを変える前に、`cf workers versions get latest` の ID が
本番の版と同じかを確かめておくと安全。

## 複数のシークレットを 1 つの版でまとめて入れる

`wrangler secret bulk <JSON ファイル>` で、複数のシークレットを 1 つの新しい版にまとめて入れられる
（1 つずつ `secret put` すると、そのたびに版が作られてデプロイされる）。

値を画面や会話のログに出したくないときは、`cf` の出力から値を取り出して JSON を作るところまでを
スクリプトの中で済ませ、`umask 077` の一時ファイルに書いて `secret bulk` に渡し、すぐ消した。

ファイルを省くと標準入力から読むので、一時ファイルも要らない。2026年12月には、別の CLI から値を読んで
`jq` で JSON を作り、そのままパイプで渡した。

```sh
SECRET=$(<値を出すコマンド>) &&
  jq -n --arg s "$SECRET" '{API_DOMAIN: "<domain>", API_CLIENT_SECRET: $s}' |
  wrangler secret bulk
unset SECRET
```

### wrangler で入れる前とあとの確かめ方

2026年12月に `wrangler secret bulk` で入れたときは、次の順で確かめた。

1. 入れる前に、本番に出ている版と、最後に upload された版が同じかを見る。`wrangler versions list --json` の
   `annotations["workers/triggered_by"]` で、upload（`version_upload`）かシークレットの変更（`secret`）かも分かる
2. 本番に出ている版の etag を控える
3. 入れたあと、新しく本番に出た版の etag が、控えた etag と同じかを見る（コードは変わらず、シークレットだけが増える）

```sh
wrangler deployments status --json | jq '.versions'
wrangler versions list --json | jq '.[-3:][] | {id, created: .metadata.created_on, trig: .annotations["workers/triggered_by"]}'
wrangler versions view <version-id> --json | jq '.resources.script.etag'
```

このときは、Worker Previews にしたあとの Worker だったため、PR のブランチを何度 push しても本番の Worker に
版は足されていなかった。プレビューを別にしていれば、この競合は起きにくいことの裏付けになる。

## 対策

- シークレットを変えたら、デプロイされた version の etag を必ず確かめる。
- 違うコードが出ていたら、main のコードをデプロイし直す。`wrangler secret put` でも同じことが起きるかは確かめていないので、こちらで設定した場合も etag を確かめる。
- プレビューを本番と別の Worker に分けている場合（Worker Previews でプレビュー専用の設定にしている場合など）は、この競合は起きにくいと考えられる（確かめてはいない）。[Cloudflare Worker Previews をプレビュー専用のリソースで使う](worker-previews.md) も参照。
