# D1 の batch で、「まだ終えていないときだけ」状態を変えて書き込む

Cloudflare D1 と Drizzle ORM を使うアプリで、お問い合わせのやりとりに「解決済み」「クローズ」の状態を足した（2026年12月）。状態は「やりとりを続けている（`open`）」から「終えた」への一方向だけで、元には戻せない。終えた後は、ユーザーも運営もメッセージを送れない。

ユーザーと運営の両方が、同時に操作することがある。そのとき、どう書けば競合でデータが崩れないかを書く。下のコードのテーブル名・列名は置き換えている。

## 何が問題か

「状態を SELECT で確かめてから書き込む」と、確認と書き込みが別の文になる。その間に相手が終えると、終えたやりとりにメッセージが入ってしまう。

D1 の `db.batch()` は、渡した文を 1 つのトランザクションで順に実行する。ただし、途中の文が 0 行しか変えなくても、後ろの文は止まらずに実行される。そのため、条件は batch のすべての文に入れる必要がある。

## 状態を変える UPDATE に、今の状態を条件として入れる

状態を変える UPDATE の `WHERE` に `status = 'open'` を入れ、`RETURNING` で変えた行を受け取る。0 行なら、変えられなかったことになる。

変えられなかった理由（見つからないのか、もう終えていたのか）は、同じ batch の最後に置いた SELECT で見分ける。同じトランザクションの中なので、別の操作に割り込まれずに読める。

```ts
const own = and(eq(threads.id, threadId), eq(threads.userId, userId));
const open = and(own, eq(threads.status, "open"));

const [, closed, [current]] = await db.batch([
  // 付随する書き込み（下の「付随する書き込みを最初の 1 回だけにする」を参照）
  completeNotifications(db, threadId, userId, sql`EXISTS (SELECT 1 FROM ${threads} WHERE ${open})`),
  db
    .update(threads)
    .set({ status, closedAt: sql`(unixepoch())`, closedBy: "user" })
    .where(open)
    .returning({ id: threads.id }),
  db.select({ status: threads.status }).from(threads).where(own),
]);

if (closed.length > 0) {
  return { status: "closed" };
}
if (!current || current.status === "open") {
  return { status: "not-found" };
}
return { status: "already-closed", current: current.status };
```

最後の SELECT は UPDATE の後に実行されるため、UPDATE が成功したときも「終えた」状態を読む。そのため、先に `RETURNING` の行数で成功を判定し、SELECT は失敗の理由を見分けるときだけ使う。

同じ状態で終えていたとき（操作の送り直しなど）は成功として扱い、別の状態で終えていたときはエラー（409 など）にした。どちらにするかは仕様で決める。

## 付随する書き込みを最初の 1 回だけにする

ユーザーが終えたときに、まだ読んでいない返信の通知を完了にしたかった。ただし、操作を送り直したとき（もう終えているとき）には何もしない。終えた後に届いた通知を、勝手に完了にしないためである。

これを「状態がまだ `open` なら」という `EXISTS` の条件で書き、**状態を変える UPDATE より前に置く**。batch の文は順に実行されるので、UPDATE の後に置くと、条件は常に偽になって何も書き込まない。

## ほかの書き込みにも同じ条件を入れる

メッセージを追加する側にも、「`open` のときだけ」の条件を入れる。Drizzle の `insert()` は `WHERE` を持てないため、`INSERT ... SELECT ... WHERE <条件>` の形の文を作るヘルパーを用意して使った。

```ts
const open = sql`EXISTS (SELECT 1 FROM ${threads} WHERE ${threads.id} = ${threadId} AND ${threads.status} = 'open')`;

const [added] = await db.batch([
  insertWhere(db, messages, { id: messageId, threadId, sender: "admin", body }, open)
    .onConflictDoNothing()
    .returning({ id: messages.id }),
  // 最初の INSERT が 0 行でも、後ろの文は実行される。同じ条件を入れておく
  db
    .update(threads)
    .set({ lastMessageAt: sql`...` })
    .where(and(eq(threads.id, threadId), eq(threads.status, "open"))),
  insertWhere(db, notifications, { /* 相手への通知 */ }, open).onConflictDoNothing(),
]);
```

## 失敗の理由を見分ける順番と、送り直しの冪等性

運営の返信は、送り直しても二重にならないよう、クライアントが決めたメッセージの ID（UUID）で送る。このとき INSERT が 0 行になる理由は 2 つある。

- 同じ ID のメッセージがすでにある（送り直し、または ID の衝突）
- やりとりを終えていた

**先に ID の有無で見分け、その後で「終えていた」と判断する。**

```ts
if (added.length > 0) {
  return "replied";
}
const [existing] = await db
  .select({ same: sql<number>`${sameReply}`.mapWith(Boolean) })
  .from(messages)
  .where(eq(messages.id, messageId));
if (existing) {
  return existing.same ? "already-replied" : "conflict";
}
// ID が使われていないのに追加できなかったのは、終えていたため
return "closed";
```

逆の順（状態を見て、終えていれば `closed`）にすると、次のことが起きる。返信は届いていたのに応答が失われ、クライアントが送り直す。その間に相手がやりとりを終えていると、送り直しがエラーになる。クライアントからは、届いた返信が失敗したように見える。ID を先に見れば、この場合は `already-replied` として成功を返せる。

## API のエラーは、クライアントの対応ごとに見分けられるようにする

「同じ ID で別の内容を送った」も「終えていた」も、HTTP では 409 になる。しかし、クライアントの対応は違う。

- 前者：入力を残し、エラーを出して送り直してもらう
- 後者：ページを読み直して、返信のフォームを消す

そこで、後者の応答に `{ "error": "...", "code": "thread-closed" }` のように `code` を付け、クライアントは `code` で分岐した。エラーの文言で分岐すると、文言を直したときに壊れる。

## 確かめたこと

sql.js に本物のマイグレーションを当てたテストで、次のことを確かめた。batch は、文を順に実行するモックに差し替えている（[D1 の batch でまとめて削除する処理を sql.js でテストする](d1-batch-delete-sqljs-test.md)）。

- 終えると、まだ読んでいない通知が完了になる。もう一度送っても `already-closed` になり、その後に届いた通知は完了にならない
- 終えた後の返信は 409（`code` 付き）になり、メッセージも通知も増えない
- 終える前に届いていた返信を同じ ID・同じ内容で送り直すと、終えた後でも `already-replied` になり、通知は変わらない
- ほかのユーザーのやりとりは `not-found` になり、変わらない

本当に同時に実行したときの振る舞いは、ローカルでは再現していない。D1 の batch が 1 つのトランザクションで実行されることを前提にしている。
