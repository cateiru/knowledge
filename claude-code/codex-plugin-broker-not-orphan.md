# codex プラグインの broker は、親が 1 でも孤児とは限らない

メモリを食う取り残されたプロセスを探していたとき、Claude Code の codex プラグイン（openai-codex の 1.0.6）の broker が、親の PID が 1 のまま 2 日以上動いていた。止めてよいかを調べたメモ（2026年12月）。

## 見えていたもの

```text
node .../openai-codex/codex/1.0.6/scripts/app-server-broker.mjs serve --endpoint unix:/tmp/cxc-<id>/broker.sock --cwd /path/to/<workspace> --pid-file /tmp/cxc-<id>/broker.pid
  └ codex app-server
```

- 親の PID は 1 で、起動したセッションはもう残っていないように見えた。
- 2 つのプロセスを合わせて約 90MB 使っていた。

## broker はワークスペースごとの共有のランタイム

プラグインのコードを読むと、broker はセッションではなくワークスペース（作業ディレクトリ）に紐付いている。

- broker の接続先は、ワークスペースごとの状態ファイル `broker.json` に書かれる。置き場所は、プラグインのデータの環境変数があればその下の `state/`、なければ `/tmp/codex-companion/` で、その下の `<workspace>-<hash>/` に置かれる。`<hash>` はワークスペースの絶対パスの SHA-256 の先頭 16 文字。
- 同じワークスペースで codex を呼ぶと、新しく起動せず、この `broker.json` の broker を再利用する。
- broker を止めるのは、セッションの終了時の SessionEnd フック（`session-lifecycle-hook.mjs`）。

```sh
cat /tmp/codex-companion/*/broker.json
```

`broker.json` の `pid` が、いま見ている broker の PID と一致すれば、そのワークスペースの共有のランタイムとして登録されている。

## 止めてよいかの判断

起動したセッションが消えて親が 1 になっていても、同じワークスペースで動いている Claude Code のセッションがあれば、そのセッションが再利用する。今回は同じディレクトリで別のセッションが作業中だったので、止めずに残した。

同じディレクトリで動いているセッションがあるかは、各 `claude` プロセスの作業ディレクトリで確かめられる。

```sh
for p in $(pgrep -x claude); do echo "$p $(readlink /proc/$p/cwd)"; done
```

いま broker につながっているクライアントがいるかは、`ss -xp` で broker のソケットにつながるほかのプロセスがあるかで見られる。broker と子の codex のあいだの接続しかなければ、その時点では使われていない。

```sh
ss -xp | grep -E 'cxc-<id>|pid=<broker の PID>'
```

止めた場合にどうなるかは試していない。コードを読んだ限りでは、次のとおり。

- broker を起動する側の処理は、`broker.json` の接続先に応答がなければ片付けて起動し直す。
- 一方で、既存の broker を再利用するだけの処理は、接続先が生きているかを確かめずに使う。止めたあとに同じワークスペースで codex を呼ぶと、つながらずに失敗する場面がありそう。

どのセッションも使っていない broker を止めるなら、`kill` ではなく broker に終了を頼むほうが安全そう（試していない）。SessionEnd フックは、ソケットに `{"id":1,"method":"broker/shutdown","params":{}}` を 1 行送って止めている。
