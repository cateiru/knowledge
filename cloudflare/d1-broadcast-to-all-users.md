# D1 で、すべてのユーザーへの通知を 1 つの batch で 1 回だけ作る

2026年12月に、運営からのお知らせを全ユーザーに送る機能を作ったときに確かめた内容。通知はユーザーごとの行（`notifications.user_id`）で、既読・完了を 1 人ずつ持つ。

## `INSERT ... SELECT FROM users` で作る

ユーザーの ID を読んでから `VALUES` を並べると、[1 つの文に渡せるバインドパラメーターの上限（100 個）](d1-bound-parameter-limit.md) に当たり、分けて書くと途中で失敗したときに一部の人にだけ届く。`users` から選んで挿入すれば、パラメーターの数は人数によらず、1 つの文で済む。

```ts
const [, added] = await db.batch([
  db.insert(notifications).select(
    db
      .select({
        id: sql`lower(hex(randomblob(16)))`.as("id"),
        userId: users.id,
        dedupeKey: sql`${`announcement:${id}:`} || ${users.id}`.as("dedupeKey"),
        title: sql`${title}`.as("title"),
        createdAt: sql`(unixepoch())`.as("createdAt"),
        // ... 残りの列もすべて書く
      })
      .from(users)
      .where(
        sql`NOT EXISTS (SELECT 1 FROM ${announcements} WHERE ${announcements.id} = ${id})`,
      ),
  ),
  db.insert(announcements).values(values).onConflictDoNothing().returning({ id: announcements.id }),
]);
```

- Drizzle の `insert().select()` では、列の既定値（`$defaultFn` の UUID など）が使われない。ID は SQL の側で作り、すべての列をテーブル定義の順に並べる。
- `Date` の列に値を渡すときは `sql.param(date, table.column)` にして、列の変換（秒への変換など）を通す。

## 送り直しても 1 回だけにする

送信の応答が届かず、画面からもう一度送られることがある。

- お知らせの ID は画面が決め（`crypto.randomUUID()`）、同じ内容の送り直しには同じ ID を使う。
- 通知の文に「同じ ID のお知らせがまだない」条件を付け、**お知らせの INSERT より前に置く**。batch の文は順に実行されるので、後に置くと条件がいつも偽になる。
- お知らせは `onConflictDoNothing().returning()` で入れ、行が返らなければ送信済み。保存してある内容と比べて、同じなら成功、違えば 409 にする。

`dedupe_key` の一意制約だけでも二重には届かないが、送り直しまでの間に登録したユーザーにだけ新しく届いてしまう。条件で防ぐと、最初に送ったときのユーザーだけになる。

手元の D1 で 118 人のユーザーに送り、118 件できること、送り直しても増えないことを確かめた。

## まとめて作ったあとの処理も見直す

通知が一度に人数分できるため、数件を前提にしていた定期送信の側にも手を入れた。

- 送信の記録を `inArray(notificationId, ids)` で読む処理・送信済みに更新する処理を、パラメーターの上限に合わせて分ける。
- 1 件ずつの UPDATE を、まとめた UPDATE にする。
- 時刻に合わせて届けたい通知（食事の時間など）が待たされないよう、お知らせは最後に送る。
- メールに 1 日の上限があるなら、お知らせで使い切ると、ほかのメールも止まる。送る画面に上限を書いておく。

## マイグレーションの順番

定期送信の条件が新しいテーブルを参照するので、テーブルを作る前にデプロイすると、お知らせ以外の通知も送れなくなる。テーブルを足すだけのマイグレーションは古いコードに影響しないため、デプロイの前に適用する。送る側（管理画面）を別にデプロイするなら、受け取る側（通知の種類と詳細のページ）を先に出す。

関連: [D1 の batch で、「まだ終えていないときだけ」状態を変えて書き込む](d1-batch-guarded-state-transition.md)、[D1 のマイグレーションを本番に手動で適用する](d1-remote-migrations.md)、[Workers の定期実行から、お知らせのメールを二重に送らずに送る](workers-send-email-digest.md)
