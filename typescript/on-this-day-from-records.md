# 「1年前のきょうのメモがあります」を、記録から決める

日記やメモのサービスで、昔の記録を思い出として見せるときの条件の決め方。2026年12月に、テストで境目を確かめながら決めた。

## ぴったり同じ日だけでは、ほとんど出ない

毎日書く人は少ないので、前後 1 日まで広げる。ただし、次の 2 つを決めておく。

- **前後の日のときは、文を変える**。「1年前のきょう」と書いて前の日の日付を添えると、文と日付が合わない。「1年前のいまごろ」にする
- **ぴったりの日を優先する**。順番は「ちょうど同じ日 → 近い年 → その日のいちばん新しいもの」にした。近い年を先にすると、2 年前の
  ちょうど同じ日の記録が、1 年前の前の日の記録に隠れる

## 2 月 29 日は、年を動かす関数で丸める

JavaScript の `Date.UTC(2025, 1, 29)` は 3 月 1 日になる。「2 月 29 日の 1 年後」を、繰り越しのまま使うと、記念日が 3 月に
ずれる。年だけを変え、うるう年でなければ 28 日にする。

```ts
function addYears(day: LocalDate, years: number): LocalDate {
  const moved = { ...day, year: day.year + years };
  return moved.month === 2 && moved.day === 29 && !isLeapYear(moved.year)
    ? { ...moved, day: 28 }
    : moved;
}
```

誕生日など、同じサービスの中の別の記念日とも、丸める向き（2 月 28 日か 3 月 1 日か）をそろえる。

## 「はじめての記録から、2年がたちました」は、数日のあいだ出す

当日だけにすると、その日に開かなかった人は 1 年待つことになる。「2年がたちました」は、数日後に読んでもまちがいにならないので、
7 日間出すことにした。「きょうで2年です」のように当日しか正しくない文なら、当日だけにする。

数日出すときは、**年末の記念日が、年が明けてからも出るか**を確かめる。`今年 - はじめの年` で年数を求めると、12 月 28 日の記念日は
1 月 3 日に「まだ来ていない今年の記念日」と比べられて消える。

```ts
const yearsOfToday = today.year - first.year;
const years =
  compare(addYears(first, yearsOfToday), today) > 0
    ? yearsOfToday - 1 // 今年の記念日はまだなので、去年のものから数える
    : yearsOfToday;
```

## 同じ記録を 2 回見せない

はじめての記録の 1 年後の日には、「1年前のきょう」と「はじめての記録から1年」が、同じ記録を指す。どちらか 1 つだけを出す。
もう片方が出ない人（条件で止めている人）からは除かないよう、「実際に出るときだけ除く」にする。

## 引用する本文は、見た目の文字で切る

`slice` は絵文字を途中で切って文字化けさせ、`Array.from` でも、つなげて 1 つに見せる絵文字（家族など）はばらばらになる。
`Intl.Segmenter` なら、見た目の 1 文字ずつ数えられる。SQL の `substr` で先に切ると同じことが起きるので、引用する数件だけ全文を読み、
アプリの側で切った。

```ts
const segmenter = new Intl.Segmenter("ja", { granularity: "grapheme" });

function truncateText(text: string, maxLength: number): string {
  const characters = Array.from(segmenter.segment(text), (s) => s.segment);
  return characters.length > maxLength
    ? `${characters.slice(0, maxLength).join("")}…`
    : text;
}
```

## 全文を読むのは、見せる数件だけにする（SQLite）

「最近 30 日」「1 年前・2 年前の前後 1 日」「いちばん古い 1 件」のように、とびとびの記録が要るときは、先に ID と日時だけで順番を付け、
選んだ記録だけを主キーで結合して本文を読む。

```sql
SELECT ranked.at, m.content
FROM (
  SELECT id, at, row_number() OVER (PARTITION BY owner_id ORDER BY at, id) AS position
  FROM memos
  WHERE owner_id = :owner
) ranked
JOIN memos m ON m.id = ranked.id
WHERE position = 1 OR at >= :recent OR (at >= :from AND at < :until)
ORDER BY at;
```

- いちばん古い 1 件を必ず含むので、アプリの側では、先頭を「はじめての記録」として扱える
- `id = (いちばん古い 1 件を求める相関サブクエリ) OR ...` と書くと、記録 1 件ごとにサブクエリが動くおそれがあるので避けた
  （比べて測ってはいない）
- その人の記録の日時は、すべて読む。1 人 3,000 件・本文 1,500 文字のデータで、sql.js の SQLite では 3 ミリ秒ほどだった。
  本番の D1 の読み取り行数は測っていない

## 「10件になりました」は、期間の前の件数と比べる

区切りの数に達したことを 7 日間だけ伝えるときは、達した日を保存しなくても、「7 日より前の件数 < 10 ≦ 今の件数」で決められる。文には、
今の件数（12 件など）を書く。

記録の日付で数えるため、昔の日付の記録を後から足したときや、古い記録に後からラベルを付けたときは出ない。出したければ、足した日・
付けた日を保存しておく必要がある。
