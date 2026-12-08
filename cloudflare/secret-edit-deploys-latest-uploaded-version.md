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

## 対策

- シークレットを変えたら、デプロイされた version の etag を必ず確かめる。
- 違うコードが出ていたら、main のコードをデプロイし直す。`wrangler secret put` でも同じことが起きるかは確かめていないので、こちらで設定した場合も etag を確かめる。
- プレビューを本番と別の Worker に分けている場合（Worker Previews でプレビュー専用の設定にしている場合など）は、この競合は起きにくいと考えられる（確かめてはいない）。[Cloudflare Worker Previews をプレビュー専用のリソースで使う](worker-previews.md) も参照。
