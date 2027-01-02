# SwiftUI のアプリに Apollo iOS を入れて GraphQL を読み書きする

2027年1月に、Xcode 27.3 と Apollo iOS 2.6.0 で確かめた。

## 型の生成

- 既定の分離が `MainActor` のプロジェクト（`SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`）でも、codegen の設定で `markTypesNonisolated` を `true` にすれば、`embeddedInTarget` でアプリのターゲットに直接入れられる。別のパッケージに分けなくてよい
- 生成のコマンド（`apollo-ios-cli`）は、GitHub のリリースにあるものを、版と SHA-256 を固定して取得する。ライブラリの版とそろえる
- `SchemaConfiguration.swift` と `CustomScalars/` は最初だけ作られ、後は上書きされない。`id` を持つ型をまとめるキャッシュのキーは、ここの `cacheKeyInfo` に書く
- CI では、生成し直してから `git status --porcelain -- <生成先>` が空かを見る。`git diff` だけでは、新しく増えたファイルに気づけない。元のスキーマだけを変えた PR でも動くよう、ワークフローの `paths` にスキーマも入れる

## キャッシュ

- エラーのある応答も、標準ではキャッシュに書かれる作りになっている（ソースを読んで判断した）。見つからなかったものが null として残り、次はエラーなしで読めてしまうため、`CacheInterceptor` を差し替えて、エラーのある応答を書かないようにした
- 書き込みの後にどの一覧が変わるかを、書き込みごとに書くのをやめ、見えている画面のデータをすべて読み直すことにした。`.task` は画面が見えるたびに動くため、見えていない画面は次に見えたときに読み直される。シートの下の画面は見えているままなので、読み直しが要る
- 読み直しは `GraphQLQueryWatcher.fetch` で行う。前の読み込みを取り消すため、書き込みの前に読み始めた古い値が、後から届いて上書きすることがない

## エラー

- ログイン切れやレート制限で HTTP のステータスが 400 番台になると、`ResponseCodeInterceptor.ResponseCodeError` が投げられる。`graphQLError` は本文全体を 1 つのエラーとして読むため、`errors` の配列の形なら `chunk` を自分で読む
- `URLError.cancelled` は失敗にせず、`CancellationError` と同じに扱う

## 送られる情報

- 標準では、ライブラリの名前と版がリクエストの本文の `extensions` に入る。要らなければ `ClientAwarenessMetadata.none` を渡す

## 手元の開発サーバーにつなぐ

- iOS 17 以降は、IP アドレスへの http の接続が既定で断られる（Apple の文書による）。**シミュレータでは例外がなくてもつながったため、シミュレータで確かめただけでは気づけない**
- `NSAllowsLocalNetworking` は入れ子の値なので、`INFOPLIST_KEY_…` のビルド設定では書けない。デバッグ用の plist を作り、`INFOPLIST_FILE[config=Debug]` で指定すると、`GENERATE_INFOPLIST_FILE` が作るものと合わさる。plist は、自動でターゲットに入るフォルダーの外に置く
- シミュレータのアプリに環境変数を渡すときは、`SIMCTL_CHILD_<名前>=<値> xcrun simctl launch <device> <bundle-id>` のように書く
