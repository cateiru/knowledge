# `startTransition` の await のあとの表示が、送信中の表示より先に出てテストが落ちる

`useTransition` の `startTransition` に async 関数を渡し、`await` のあとで state を更新するフォームのテストが、CI でだけ落ちることがある。2026年12月に、React 19 と Testing Library（Vitest・jsdom）で起きた。手元では何度流しても通り、CI では同じテストが 2 回続けて落ちた。

## 症状

フォームは次のような作りになっている。保存に失敗すると入力欄の下にエラーを出し、送信中はボタンを「保存中...」にして押せなくする。

```tsx
const [isPending, startTransition] = useTransition();

const handleSubmit = (event: FormEvent<HTMLFormElement>) => {
  event.preventDefault();
  startTransition(async () => {
    const result = await action({ name });
    setFieldErrors(result.fieldErrors ?? {});
  });
};

// ...
<Button type="submit" isDisabled={isPending}>
  {isPending ? "保存中..." : "追加する"}
</Button>
```

テストは、エラーが出たのを確かめた直後に、もう一度ボタンを押していた。

```tsx
fireEvent.click(screen.getByRole("button", { name: "追加する" }));
await screen.findByText("<エラーの文言>");
fireEvent.click(screen.getByRole("button", { name: "追加する" }));
```

CI では 3 行目の `getByRole` が「追加する」のボタンを見つけられずに落ちた。失敗のログに出た DOM では、エラーの文言は表示されているのに、ボタンはまだ「保存中...」で `disabled` だった。

## 原因

React のドキュメントにあるとおり、`startTransition` に渡した async 関数の中でも、`await` のあとの state の更新は transition として扱われない。そのため、`await` のあとの `setFieldErrors` は先に描画されることがあり、`isPending` が `false` に戻るのはそのあとになる。この間は「エラーは出ているが、ボタンはまだ送信中」の表示になる。

この間の長さは実行環境の負荷で変わるとみられる（推測）。手元では一度も再現せず、テストファイルを増やした CI でだけ続けて落ちた。テストファイルが増えて並列に動くテストの負荷が変わったのがきっかけだと考えているが、確かめてはいない。

## 直し方（テスト）

ボタンが「追加する」に戻るのを `findByRole` で待ってから押す。

```tsx
fireEvent.click(screen.getByRole("button", { name: "追加する" }));
await screen.findByText("<エラーの文言>");
// await のあとのエラーの表示は、送信中の表示が戻るより先に描画されることがあるため、
// ボタンが戻るのを待ってから押す
fireEvent.click(await screen.findByRole("button", { name: "追加する" }));
```

この直し方で CI が通るようになった。エラーを見つけたあとに入力欄を変えるなど、別の操作を挟んでからボタンを押しているテストも、同じ理由で落ちうるので、同じように直しておくとよい。

## 部品のほうで直すなら（試していない）

React のドキュメントでは、`await` のあとの更新も transition に含めたいときは、もう一度 `startTransition` で包むよう案内している。こうすると、エラーの表示と送信中の表示の解除が同じタイミングで描画されるはずだが、試してはいない。

```tsx
startTransition(async () => {
  const result = await action({ name });
  startTransition(() => {
    setFieldErrors(result.fieldErrors ?? {});
  });
});
```

利用者から見ると、エラーと「保存中...」が一瞬だけ同時に出るだけなので、テストだけを直した。
