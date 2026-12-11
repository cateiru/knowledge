# 別のページから、フォームに初期値を入れた状態で開く

2026年12月に、Next.js（App Router）のアプリで「検索して見つからなかったときに、検索した条件を書いた問い合わせのフォームを開き、ユーザーは送信するだけにする」という導線を作ったときのメモ。

## 本文そのものではなく、構造化した条件を URL で渡す

`/contact?body=...` のように本文をそのまま URL で受け取ると、作り方は簡単だが、次の問題がある。

- 誰でも任意の文を入れたリンクを作れる。ユーザーが中身を読まずに送ると、その人の名前で他人が書いた文を送ることになる。
- 本文が長いと URL も長くなる。

そこで、検索ページの条件（検索クエリ）を 1 つのクエリにまとめて渡し、フォームのページ（Server Component）で条件を読み直して本文を作るようにした。

```text
/contact?<param>=<エンコードした検索クエリ>
```

```ts
// フォームのページ（Server Component）
const criteria = parseSearchParams(
  Object.fromEntries(new URLSearchParams(params["<param>"] ?? "")),
);
const defaultBody = hasCriteria(criteria) ? buildBody(criteria) : undefined;
```

- 検索ページと同じパーサー（選択肢にない値を捨てる・長さを切る）を通すので、検索ページで受け付けない値は本文にも入らない。
- 値が配列（同じ名前のクエリが 2 つ）のときや、条件が 1 つもないときは、初期値なしの普通のフォームを出す。
- 条件ごとの長さの上限から、本文がフォームの文字数の上限に収まることをテストで確かめた。

平らな形（`/contact?from=<種類>&q=...&type=...`）にすれば二重のエンコードがなくなり URL は読みやすくなる。ただし、下のページ送りで引き継ぐクエリが増えるので、今回は 1 つの値にまとめた。

## 初期値が変わったら key でフォームを作り直す

クライアントのフォームは、初期値を `useState(defaultBody)` で持つ。App Router では、同じページのまま検索パラメーターだけが変わると、クライアントのコンポーネントの状態は残る。別の条件で開き直したときに古い本文が残らないよう、初期値を `key` にしてフォームを作り直す。

```tsx
<CreateForm key={defaultBody} defaultBody={defaultBody} action={createAction} />
```

## 同じページのリンクでは、元のクエリを引き継ぐ

フォームと同じページに、これまでの問い合わせの一覧とページ送りがあった。ページ送りのリンクが `?page=2` だけだと、移った先では条件のクエリがなくなり、初期値が `undefined` になる。すると `key` が変わってフォームが作り直され、ユーザーが書き足した内容が消える。

ページ送りのリンクを作る関数に、引き継ぐクエリを渡せるようにして直した。

```ts
export function buildPageHref(
  basePath: string,
  page: number,
  params?: Record<string, string>,
): string {
  const query = new URLSearchParams(params);
  if (page > 1) {
    query.set("page", String(page));
  }
  const search = query.toString();
  return search === "" ? basePath : `${basePath}?${search}`;
}
```

この見落としは、実装前に設計をレビューしてもらったときに指摘された。`key` でフォームを作り直す作りにしたときは、同じページの中のリンク（ページ送り・並べ替え・絞り込み）が初期値の元のクエリを落としていないかも確かめる。

## そのほかに入れたもの

- フォームの上に「条件を入れました。そのまま送信できます」という案内を出した。ユーザーが書き換える必要があるのか迷わないようにするため。
- もとのフォームは、送信に失敗したとき（上限・レート制限など）も入力した内容が消えないよう、`<form action>` ではなく `onSubmit` で受けて action を自分で呼ぶ作りになっていた（React 19 の form action は送信後にフォームを reset するため）。初期値を足しても、この作りはそのまま使えた。失敗時に内容が残ることは、今回は動かして確かめていない。
