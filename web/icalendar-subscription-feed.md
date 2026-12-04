# カレンダーアプリが購読する iCalendar のフィードを返す

2026年12月に、Next.js 16 の App Router（Cloudflare Workers の上で OpenNext で動かしている）で、Google カレンダーや iPhone のカレンダーが「URL で追加」「照会カレンダー」で読む iCalendar（RFC 5545）のフィードを作ったときのメモ。ユーザーごとに秘密の URL を発行し、アプリの予定（掃除の予定日・通院・誕生日など）を返す。

ライブラリは使わず、書き出しを自前で書いた。予定の種類が少なく、必要な規則（エスケープ・折り返し・日付の書き方）が小さいため。

## URL とトークン

- URL は `https://<app-domain>/calendar/<token>.ics` の形にした。カレンダーアプリはログインできないため、URL のトークンだけで本人を見分ける。
- トークンは 32 バイトの乱数を base64url にしたもの（43 文字）。DB にはトークンの SHA-256 のハッシュだけを保存し、URL は発行した画面でだけ表示する。API トークンと同じ扱い。
- 作り直すと古い URL は使えなくなる。ユーザーごとに 1 つだけにし、行を upsert してハッシュを入れ替える。
- トークンの形が違う・見つからない（作り直した・停止した）ときは、区別せずに 404 を返す。
- ログインを求める middleware があるなら、`/calendar` を公開のパスに加える。

## 書き出しの規則

### 行の区切りと折り返し

- 行の区切りは CRLF。最後の行にも付ける。
- 1 行は 75 オクテットまで。超える行は、続きの行の先頭に空白 1 つを付けて折り返す。
- 数えるのは文字数ではなく UTF-8 のバイト数。日本語は 1 文字 3 オクテットなので、文字の途中で切らないよう 1 文字ずつ数える。続きの行の先頭の空白も 75 に数える。

```ts
const encoder = new TextEncoder();

function foldLine(line: string): string {
  if (encoder.encode(line).length <= 75) return line;
  const lines: string[] = [];
  let current = "";
  let octets = 0;
  for (const char of line) {
    const size = encoder.encode(char).length;
    if (octets + size > 75) {
      lines.push(current);
      current = " ";
      octets = 1;
    }
    current += char;
    octets += size;
  }
  lines.push(current);
  return lines.join("\r\n");
}
```

書き出したものは、Python の標準ライブラリだけで「すべての行が CRLF で終わる」「最長の行が 75 オクテット以下」「`BEGIN:VEVENT` の数」を確かめた。

### TEXT のエスケープ

`SUMMARY` などの TEXT の値は、`\` `;` `,` の前に `\` を付け、改行を `\n` にする。`UID` もユーザーの入力を含みうるなら同じようにエスケープする。

`URL` は TEXT ではなく URI なので、エスケープしない。ただし改行が混ざると次の行を作れてしまうため、改行だけは取り除く。

### 日時

- 時刻のある予定は UTC で `20261204T090000Z` のように書く。`TZID` を付けた現地時刻にしなくてよい。
- 終日の予定は `DTSTART;VALUE=DATE:20261204` と書く。`DTEND` は最後の日の**翌日**（その日を含まない）。12 月 4 日〜6 日の予定なら `DTEND;VALUE=DATE:20261207`。
- `DTEND` を省くと、終日の予定は 1 日、時刻のある予定は開始と同時に終わる予定になる。終わりの時刻を記録していない予定（通院など）は、適当な長さを決めずに省いた。
- DB に「日本時間の時計の数字を UTC として」保存しているときは、9 時間引いて実際の日時に直してから書く。

### カレンダー全体

```text
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//<Org>//<Product>//JA
CALSCALE:GREGORIAN
METHOD:PUBLISH
NAME:<カレンダーの名前>
X-WR-CALNAME:<カレンダーの名前>
REFRESH-INTERVAL;VALUE=DURATION:PT60M
X-PUBLISHED-TTL:PT60M
X-WR-TIMEZONE:Asia/Tokyo
BEGIN:VTIMEZONE
...
END:VTIMEZONE
BEGIN:VEVENT
...
END:VEVENT
END:VCALENDAR
```

- 名前と読み直す間隔は、RFC 7986 の `NAME`・`REFRESH-INTERVAL` と、それより前から使われている `X-WR-CALNAME`・`X-PUBLISHED-TTL` を両方書いた。ただし間隔は目安で、実際にいつ読み直すかはカレンダーアプリが決める（Google カレンダーは数時間おきと言われている。この作業では確かめていない）。
- RFC 5545 では VCALENDAR に部品（VEVENT など）が 1 つ以上必要。予定が 1 つもないユーザーでも有効なカレンダーになるよう、使わない `VTIMEZONE`（`Asia/Tokyo`、`+0900`）を必ず入れた。
- 各予定に `TRANSP:TRANSPARENT` を付け、予定の時間を「予定あり」にしないようにした。掃除や通院の予定で、ほかの人から見た空き時間を埋めないため。
- `UID` は、同じ予定なら中身が変わっても同じ値にする（`cleaning-<id>@<app-domain>` など）。カレンダーアプリは UID で予定を置き換える。

### 毎年の予定と 2 月 29 日

誕生日は `RRULE:FREQ=YEARLY` で毎年の予定にする。2 月 29 日生まれは、そのままでは平年に出てこない。`RRULE:FREQ=YEARLY;BYMONTH=2;BYMONTHDAY=-1`（2 月の最後の日）にすると、平年は 2 月 28 日、うるう年は 2 月 29 日になる（RFC 5545 の規則から。各カレンダーアプリでの表示は確かめていない）。

## Route Handler

```ts
// src/app/calendar/[file]/route.ts
import { after } from "next/server";

export const dynamic = "force-dynamic";

export async function GET(
  request: Request,
  { params }: { params: Promise<{ file: string }> },
) {
  const { file } = await params;
  return respondCalendarFeed(request, file, (task) => after(task));
}
```

- 応答のヘッダーは次のようにした。
  - `Content-Type: text/calendar; charset=utf-8`
  - `Content-Disposition: inline; filename="<name>.ics"`
  - `Cache-Control: private, no-store`（ユーザーごとの中身を CDN に置かない）
  - `X-Robots-Tag: noindex`
- HEAD は書かなくても、Next.js が GET から作る。手元で HEAD を送り、200 で本文がないことを確かめた。
- `[file]` から末尾の `.ics` を外してトークンを取り出すので、`.ics` を付けない URL でも同じ予定が返る（手元で確かめた）。

### 最後に読まれた日時

「カレンダーアプリが最後に読んだ日時」を設定画面に出すため、読まれた日時を記録した。

- 応答を遅らせないよう、`after()` で応答のあとに書く。
- アプリは何度も読みに来るため、毎回は書かない。`UPDATE ... WHERE token_hash = ? AND (last_accessed_at IS NULL OR last_accessed_at < ?)` で、前回から 1 時間たったときだけ書く。

### レート制限

レート制限（Workers Rate Limiting）は、IP アドレスではなく**トークンの持ち主（ユーザー）ごと**に数えた。Google カレンダーのようなサービスは、多くの人の URL を同じサーバー群（同じ IP アドレス）から読みに来ると考えられるため、IP アドレスで数えると無関係な人どうしで上限を分け合ってしまう（実際の取得元の IP アドレスは確かめていない）。

トークンを確かめる前は持ち主が分からないので、制限はトークンが見つかったあとにかける。

## 気を付けること

- URL にトークンが入るため、Workers Logs などのリクエストのログに URL ごと残る。ログを見られる人は限られるが、気になるならログの設定を見直す。
- 予定には、カレンダーアプリ（外部のサービス）に渡してよい情報だけを載せる。今回は名前と予定の種類だけにし、通院の理由などの詳しい記録は載せず、アプリのページの URL を添えた。
- 停止（URL の削除）しても、すでにカレンダーアプリに表示された予定は、アプリ側で購読を削除するまで残ることがある。画面とヘルプにそう書いた。
