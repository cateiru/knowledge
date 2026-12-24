# 利用者が切り替わったとき、QueryClient を替えるだけでは前の人のデータが残る

2026年12月に、TanStack Query（`@tanstack/react-query` 5.108）で確かめた。

## 起きたこと

ログアウトや利用者の切り替えで、前の人のデータを消したい。`QueryClientProvider` に渡す `QueryClient` を、ユーザー ID が
変わったら新しくした。しかし、表示中の部品は前の人のデータを表示し続けた。

`useQuery` は、最初に描画したときの `QueryClient` を使い続ける。

## 対処

Provider をユーザー ID の `key` で作り直し、中の部品ごと作り直す。

```tsx
function DataProvider({ userId, children }) {
  return <UserData key={userId}>{children}</UserData>;
}

function UserData({ children }) {
  const [client] = useState(() => new QueryClient());
  return <QueryClientProvider client={client}>{children}</QueryClientProvider>;
}
```

## 編集画面では、前に読んだ値を初期値にしない

`useQuery` は、前に読んだ値があればすぐに返し、裏で読み直す。入力欄の初期値（`defaultValue`）に使うと、古い値のまま固定され、
保存するとほかの人の変更を戻してしまう。編集画面では `isFetchedAfterMount` が true になるまで読み込み中として扱う。
