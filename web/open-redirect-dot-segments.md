# ログイン後の戻り先の検証で、ドットセグメントから `//<ホスト>` が作られる

2026年12月に、ログイン後の戻り先（`/login?callbackUrl=...` の値）を検証する関数で見つけて直した。Node.js の `URL` で再現を確かめた。

## 何が起きるか

戻り先をアプリ内のパスに限るため、次のように確かめていた。

- 入力が `/` で始まり、`//` で始まらない
- `\`・制御文字（タブ・改行など）を含まない
- `new URL(value, <仮のオリジン>)` で解釈した結果のオリジンが、仮のオリジンのまま
- 解釈したあとの `pathname`・`search`・`hash` をつないで返す

ところが、`URL` で解釈するとドットセグメント（`.`・`..`）が取り除かれるため、入力の先頭が `//` でなくても、解釈後のパスが `//` で始まることがある。これを `Location` に返すと、ブラウザは `//<ホスト>` をプロトコル相対 URL として扱い、外部のサイトへ移ってしまう（オープンリダイレクト）。

```sh
node -e '
for (const v of ["/.//evil.example", "/a/..//evil.example", "/%2e//evil.example", "/x/%2e%2e//evil.example?a=1"]) {
  const u = new URL(v, "http://app.invalid");
  console.log(v, "=>", u.origin, u.pathname + u.search);
}'
```

```text
/.//evil.example => http://app.invalid //evil.example
/a/..//evil.example => http://app.invalid //evil.example
/%2e//evil.example => http://app.invalid //evil.example
/x/%2e%2e//evil.example?a=1 => http://app.invalid //evil.example?a=1
```

注意する点は次のとおり。

- 解釈した時点ではオリジンは仮のオリジンのままなので、オリジンの比較では見つからない。
- `%2e`・`%2E%2E` のようにパーセントエンコードしたドットも、ドットセグメントとして取り除かれる。入力の文字列を見て `.` を探すだけでは足りない。
- 途中の `//`（`/a//b`）は取り除かれずに残るので、`..` で手前のセグメントを消すと先頭に出てくる。

## 対処

解釈したあとのパス（`url.pathname`）が `//` で始まるときも、既定値（`/` など）にする。入力の先頭の確認は残したうえで、解釈後の値でも確かめる。

```ts
const url = new URL(value, BASE_ORIGIN);
if (url.origin !== BASE_ORIGIN || url.pathname.startsWith("//")) {
  return DEFAULT_CALLBACK_URL;
}
return `${url.pathname}${url.search}${url.hash}`;
```

返す値を解釈後のものにしている以上、確かめるのも解釈後の値にそろえる、という考え方。解釈前の入力だけを確かめて、解釈後の値を返すと、間の変換（ドットセグメントの除去・タブや改行の除去など）がすき間になる。

## テストに入れたもの

既定値にするもの。

- `/.//evil.example`
- `/a/..//evil.example`
- `/%2e//evil.example`
- `/%2E%2E//evil.example`
- `/cats/%2e%2e//evil.example/path?x=1#y`

今までどおり通すもの。

- クエリの値に外部の URL を含むパス（OAuth の同意画面の `?redirect_uri=https%3A%2F%2F...` など）。クエリはパスではないので外部への遷移にはならない。
- ドットセグメントを取り除いたアプリ内のパス（`/cats/./abc` → `/cats/abc`）
- 途中に `//` を含むパス（`/cats//abc`）

修正前のコードで、追加した 5 件が `//evil.example...` を返して失敗し、修正後に通ることを確かめた。
