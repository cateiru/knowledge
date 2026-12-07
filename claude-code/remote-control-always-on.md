# Claude Code の Remote Control を、すべてのセッションで有効にする

Claude Code の Remote Control (ほかの端末からセッションを見たり操作したりする機能) を、起動するたびに自動で有効にする設定のメモ。2026年12月に Claude Code 2.1.337 で確かめた。

## 設定

ユーザー設定 `~/.claude/settings.json` に `remoteControlAtStartup` を書く。

```json
{
  "remoteControlAtStartup": true
}
```

`/config` の「Enable Remote Control for all sessions」を `true` にしても同じ値が書かれる。この項目の選択肢は `true`、`false`、`default` の 3 つで、`default` を選ぶとキーそのものが消える。

1 回だけ有効にしたいときは、起動時にフラグを付ける。

```sh
claude --remote-control <name>
```

`<name>` は省略できる。名前を付けないときのセッション名の接頭辞は、既定ではホスト名になる (`--remote-control-session-name-prefix` で変えられる)。

## 注意すること

- プロジェクトの `.claude/settings.json` や `.claude/settings.local.json` に `true` を書いても有効にはならない。リポジトリ単位の設定で Remote Control を有効にすることはできず、無視されたという警告が出る。
- 逆に、プロジェクトかローカルの設定に `false` があると、ユーザー設定が `true` でもそのリポジトリでは無効になる。特定のリポジトリだけ Remote Control が始まらないときは、まずここを確かめる。
- 組織のポリシーや managed settings で値が固定されていると、`/config` から変えられない。
- 古いバージョンの `replBridgeEnabled` という設定は、`remoteControlAtStartup` に移し替えられる。

上の「注意すること」は、公式ドキュメントではなく、Claude Code の本体に含まれる設定の説明文と処理から読み取ったもの。プロジェクト設定の `false` で実際に無効になるところまでは試していない。

## 設定が効いていないか確かめる手順

どこかで上書きされていないかは、設定ファイルを検索すると分かる。

```sh
grep -rn remoteControlAtStartup ~/.claude/settings.json /path/to/repo/.claude/ 2>/dev/null
```

ユーザー設定に `true` があり、プロジェクトとローカルに `false` がなく、組織のポリシーもなければ、すべてのセッションで有効になる。
