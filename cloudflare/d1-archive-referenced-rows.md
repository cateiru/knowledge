# ほかの行から参照されているデータに「アーカイブ」を足す（D1 と Drizzle）

Cloudflare D1 と Drizzle ORM を使うアプリで、記録やテンプレートから参照される「商品」に、アーカイブ（一覧と選択肢から隠し、いつでも戻せる）を足した（2026年12月）。列は `archived_at`（NULL 可の日時）を 1 つ足すだけで済むが、参照している側の扱いを決めておかないと、保存できない・一部だけ保存されるといった不具合になる。決めたことと、SQL の書き方を残す。

下のコードのテーブル名・列名は置き換えている。

## 先に決めること

| 場面 | 決めたこと | 理由 |
| --- | --- | --- |
| 過去の記録・グラフ・出力 | アーカイブした商品もそのまま出す | 隠すと、過去の内容が欠ける |
| 過去の記録の編集 | もともと選んでいた商品だけは残せる。新しくは選べない | 一律に断ると、日時やメモを直すだけの保存もできなくなる |
| テンプレートで使っている商品 | アーカイブできない（理由を表示する） | テンプレートを選んだときに、選べない商品が入力されてしまう |
| アーカイブ中の編集・削除・画像の変更 | できない。先に戻す | 画像の付け替えは別の経路で書き込むことが多く、見落としやすい |
| 外部の一覧から「追加済み」の商品をもう一度追加する | 「追加済み」ではなく「戻す」を出す | 重ねて追加できない作りだと、一覧にないのに追加もできない状態になる |
| すべてアーカイブしたとき | 「まだ登録がありません」ではなく、アーカイブへの導線を出す | 消えたように見える |

記録の編集画面では、選択肢を「アーカイブしていない商品 + その記録が今使っている商品」にする。保存するときも、今の明細の商品 ID を読んで渡し、そこにないアーカイブ済みの商品だけを断る。

## アーカイブする UPDATE に、参照がないことを条件として入れる

「テンプレートで使われていないか」を SELECT で確かめてから UPDATE すると、その間にテンプレートへ追加されることがある。条件は UPDATE の `WHERE` に入れ、変わった行数で成否を判定する。

```ts
const archived = await db
  .update(products)
  .set({ archivedAt: new Date() })
  .where(
    and(
      eq(products.id, id),
      isNull(products.archivedAt),
      notExists(
        db
          .select({ id: templateItems.id })
          .from(templateItems)
          .where(eq(templateItems.productId, id)),
      ),
    ),
  )
  .returning({ id: products.id });
```

## 参照する側の書き込みにも、逆向きの条件を入れる

反対に、テンプレートの保存中に商品がアーカイブされることもある。明細を 1 行ずつ `INSERT ... SELECT ... WHERE` で入れている場合、「その行の商品がアーカイブされていない」を条件にすると、**アーカイブされた商品の行だけが抜けた、一部だけのテンプレートが保存される**。

D1 の `batch()` は、0 行しか変えない文があっても後ろの文を止めない。そのため「すべての商品がアーカイブされていない」という同じ条件を、batch のすべての文（親の INSERT・UPDATE、明細の DELETE、明細の INSERT）に入れる。こうすると、1 つでもアーカイブされていれば何も書き込まれない。

```ts
function noArchivedProduct(productIds: string[]) {
  // JSON で渡すと、商品の数によらずバインドパラメーターが 1 個で済む
  const ids = JSON.stringify(productIds);
  return sql`NOT EXISTS (
    SELECT 1 FROM ${products}
    WHERE ${products.id} IN (SELECT value FROM json_each(${ids}))
      AND ${products.archivedAt} IS NOT NULL
  )`;
}
```

## 列を足したときに、INSERT ... SELECT も直す

Drizzle の `insert(table).select(...)` は、テーブルのすべての列を SELECT に書く必要がある。NULL 可の列を足しただけでも、既存の `INSERT ... SELECT` は型エラーになるため、新しい列の値を足す。

```ts
archivedAt: sql`NULL`.as("archived_at"),
```

## マイグレーションの順番

NULL 可の列を足すだけなので、古いコードは新しい列があっても動く。反対に、新しいコードは列がないと動かない。マイグレーションを手動で適用する構成では、デプロイの前に適用する。

## 関連

- [D1 の batch で、「まだ終えていないときだけ」状態を変えて書き込む](d1-batch-guarded-state-transition.md)
- [外部キーのない参照先が論理削除される競合を、文の中の条件で防ぐ](d1-polymorphic-soft-delete-race.md)
- [D1 のバインドパラメーターの上限（100 個）を超えて 500 になる](d1-bound-parameter-limit.md)
