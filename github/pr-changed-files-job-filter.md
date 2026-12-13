# PR の変更ファイルで、ジョブを実行するかを決めるときの落とし穴

## 状況

GitHub Actions で、PR で変わったファイルを見て、時間のかかるジョブ（VRT など）を実行するかを決めていた。
判定のジョブは、PR のファイル一覧の API（`pulls/<番号>/files`）からファイル名を取り、正規表現に当てはまるものがあれば `true` を出力する。

```sh
FILES="$(gh api --paginate "repos/${GITHUB_REPOSITORY}/pulls/${PR_NUMBER}/files" \
  --jq '.[].filename')"
if grep -qE "$PATTERN" <<<"$FILES"; then
  echo "run=true" >> "$GITHUB_OUTPUT"
fi
```

2026年12月に、判定のジョブを 1 つにまとめ、「リポジトリのほとんどを使うアプリ」の判定を足したときに、次の落とし穴に気づいた。
version だけを上げた `package.json` を一覧から除く方法は [PR の変更検知で、version だけを上げた package.json を除く](ignore-version-only-package-json.md) に書いた。

## 許可リストではなく、無視リストにする

ほとんどのファイルを使うアプリでは、「使うファイル」を並べると漏れが出やすい。
「使わないファイル」（ほかのパッケージ、ドキュメント、単体テスト、ほかのワークフローなど）を並べ、それ以外のファイルを 1 つでも変えたら実行する。
新しく足したファイルは、無視リストに足すまで実行の対象になるので、漏れても安全側（実行する）に倒れる。

```sh
IGNORE_PATTERNS=(
  # アプリが使わないパッケージ
  '^packages/(admin|lp)/'
  # ドキュメント・インフラ
  '^(docs|infra)/'
  # Markdown・単体テスト
  '\.md$'
  '\.test\.tsx?$'
)
IGNORE="$(IFS='|'; echo "${IGNORE_PATTERNS[*]}")"
# 無視リストに当てはまらない行が 1 行でもあれば true
grep -qvE "$IGNORE" <<<"$FILES"
```

bash の配列にすると、パターンごとにコメントを書ける。
`IFS='|'` で `|` でつなぐと、`^a|^b|c$` のような 1 つの ERE になる。

無視リストに入れる前に、そのファイルを本当に使っていないかを確かめる。
たとえば、運用のスクリプトの置き場（`scripts/`）を無視しようとしたら、VRT のログインの準備（Playwright の setup）がその中のスクリプトを実行していた。

## 空の一覧を here-string で渡すと、grep -v が当てはまる

`<<<"$FILES"` の here-string は、末尾に改行を足す。
`$FILES` が空でも空行が 1 行渡るので、`grep -qvE "$IGNORE"` は「無視リストに当てはまらない行（空行）がある」として成功する。

version だけを上げた `package.json` を一覧から除いていると、それしか変えていない PR で一覧が空になる。
このときに実行しないなら、先に空かどうかを確かめる。

```sh
if [ -z "$FILES" ]; then
  echo "run=false" >> "$GITHUB_OUTPUT"
  exit 0
fi
```

許可リストの `grep -qE '^(...)'` は、空行に当てはまらないので、この問題は起きない。

## grep の終了コード 2 を「当てはまらない」と区別する

`if grep -qE "$PATTERN" <<<"$FILES"; then` と書くと、正規表現の誤りで grep が失敗したとき（終了コード 2）も `else` に進む。
判定の式を書き間違えると、エラーにならずに黙ってジョブが飛ばされる。
終了コードを受け取って、0・1 以外ならステップを失敗させる。

```sh
decide() {
  local name="$1"
  shift
  local status=0
  grep -q "$@" <<<"$FILES" || status=$?
  case "$status" in
    0) echo "${name}=true" >> "$GITHUB_OUTPUT" ;;
    1) echo "${name}=false" >> "$GITHUB_OUTPUT" ;;
    *) exit "$status" ;;
  esac
}

decide app -vE "$IGNORE"
decide admin -E '^(packages/admin/|pnpm-lock\.yaml$)'
```

`decide` は `$(...)` の中で呼ばない。
コマンド置換はサブシェルで動くので、中の `exit` はサブシェルを終わらせるだけになる。
bash で確かめると、`set -e` のもとで `x=$(f)` の代入はそこで止まったが、`echo "$(f)"` のようにコマンドの引数に書いたときは止まらずに次へ進んだ。
一方、`if f; then` のように `if` の条件の中で呼んだ関数の `exit` は、`set -e` が効かない場面でもシェルごと終わらせた。

## 名前を変えたファイルは、変える前の名前でも探す

ファイル一覧の API は、名前を変えたファイルの元の名前を `previous_filename` に入れて返す（`status` が `renamed` のとき）。
`.filename` だけを見ると、アプリのファイルを無視リストの場所（ほかのパッケージなど）へ移した PR で、アプリの判定が `false` になる。
jq で両方の名前を出す。

```text
.[] | .filename, (.previous_filename // empty)
```

`//` は左が `null` のときに右を使うので、名前を変えていないファイルでは元の名前を出さない。

## ファイル一覧の API の上限

GitHub のドキュメントでは、`pulls/<番号>/files` が返すのは最大 3,000 ファイルまでとされている（今回は上限に届く PR では試していない）。
上限に届くと一覧が途中で切れ、判定が外れうるので、そのときはすべて実行する。
変わったファイルの数は、`pull_request` イベントのペイロードの `changed_files` にある。

```yaml
env:
  CHANGED_FILES: ${{ github.event.pull_request.changed_files }}
run: |
  if [ "${GITHUB_EVENT_NAME}" != "pull_request" ] || [ "${CHANGED_FILES:-0}" -ge 3000 ]; then
    echo "run=true" >> "$GITHUB_OUTPUT"
    exit 0
  fi
```

push イベントでは `changed_files` が空になるので、`${CHANGED_FILES:-0}` で 0 にしてから比べる。

## パイプではなく here-string で渡す

`gh api --paginate ... | grep -q` とパイプでつなぐと、grep が最初の一致で終わったあとも gh が書き込もうとして SIGPIPE で失敗し、`pipefail` のせいで「一致なし」と判定されることがある。
一覧を変数に受け取ってから here-string で渡す。
（これは元の実装のコメントにあった理由で、今回は再現を試していない。）

## 手元で判定を確かめる

ワークフローの `run:` を YAML から取り出し、`gh` を偽物に差し替えて、ファイル一覧を変えながら実行した。

```sh
# ワークフローから run: と jq の式を取り出す
python3 - <<'EOF'
import yaml
d = yaml.safe_load(open(".github/workflows/<workflow>.yml"))
step = d["jobs"]["<job>"]["steps"][0]
open("/path/to/run.sh", "w").write(step["run"])
open("/path/to/jq.txt", "w").write(step["env"]["FILES_JQ"])
EOF
```

偽物の `gh` は、環境変数の JSON を最後の引数（`--jq` の式）で絞って出力する。

```sh
#!/bin/bash
printf '%s' "$FAKE_JSON" | jq -r "${@: -1}"
```

```sh
FAKE_JSON='[{"filename":"packages/admin/a.ts","previous_filename":"src/a.ts"}]' \
  GITHUB_EVENT_NAME=pull_request CHANGED_FILES=1 GITHUB_OUTPUT=/dev/null \
  GITHUB_REPOSITORY=x/y PR_NUMBER=1 FILES_JQ="$(cat /path/to/jq.txt)" \
  PATH="/path/to/fakebin:$PATH" bash /path/to/run.sh
```

確かめたこと（2026年12月）:

- 空の一覧で `[ -z "$FILES" ]` を入れる前は、アプリの判定が `true` になった。
- 正規表現をわざと壊すと、ステップが終了コード 2 で失敗した。
- `src/a.ts` から `packages/admin/a.ts` への名前の変更で、アプリの判定も `true` になった。

zsh で `cat > file` を使うと、`noclobber` で既存のファイルを上書きできず、古い偽物の `gh` のまま試してしまった。
上書きするときは `>|` を使う（[zsh で、既存のファイルへのリダイレクトや cp・rm が止まる](../shell/zsh-noclobber-cp-interactive.md)）。
