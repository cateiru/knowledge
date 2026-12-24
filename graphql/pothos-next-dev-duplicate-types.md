# Pothos の builder を共有すると、next dev でファイルを変えたときに型の重複エラーになる

2026年12月に、Pothos（`@pothos/core` 4.18）と Next.js 16.5 の Route Handler で確かめた。

## 起きたこと

Pothos の説明でよく見る、1 つの `builder` をモジュールの直下で作り、機能ごとのファイルが import して型を足す書き方をした。
最初は動くが、`next dev` のまま型の定義のファイルを変えると、次のリクエストから `PothosSchemaError`（同じ名前の型の重複）で
500 になった。

変えたファイルだけが実行し直され、変えていない `builder` のモジュールは前のまま残る。そのため、同じ型をもう一度足すことになる。

## 対処

機能ごとのファイルを「builder を受け取って型を足す関数」にし、スキーマを作るたびに新しい builder を作る。

```ts
// user.ts
export function defineUser(builder: Builder) {
  builder.queryField("viewer", (t) => /* ... */);
}

// schema.ts
const DEFINITIONS = [defineUser, definePost];

export function createSchema() {
  const builder = createBuilder();
  for (const define of DEFINITIONS) {
    define(builder);
  }
  return builder.toSchema();
}
```

## ほかのファイルから使う型の目印（ref）

`builder.objectRef()` や `new ObjectRef()` をモジュールの直下に置くと、同じ問題が残った。ref が builder の状態を持つため。
「builder を渡すと、その builder の ref を返す関数」にし、`WeakMap` で builder ごとに 1 つだけ作ると直った。

```ts
export function sharedObjectRef<Shape>(name: string) {
  const refs = new WeakMap<Builder, ReturnType<typeof create>>();
  const create = (builder: Builder) => builder.objectRef<Shape>(name);
  return (builder: Builder) => {
    const ref = refs.get(builder) ?? create(builder);
    refs.set(builder, ref);
    return ref;
  };
}
```
