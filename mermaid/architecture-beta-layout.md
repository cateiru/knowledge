# Mermaid の architecture-beta で崩れない構成図を書く

2026年12月に、Web アプリのクラウド構成（クライアント・Worker・ストレージ・外部サービス）を Mermaid の `architecture-beta` で描いたときのメモ。mermaid 11.17.2 で、描画しては直すのを 8 回ほど繰り返して分かったことをまとめる。

## 前提: 線の向きが、そのまま位置の制約になる

`architecture-beta` では、線を `a:R --> L:b` のように「どの辺から出て、どの辺に入るか」で書く。これは「`b` は `a` の右にあり、高さがそろう」という位置の制約として扱われる。`T`・`B` なら縦にそろう。

そのため、書く前に方眼紙の上の配置（何列目・何行目に置くか）を決め、すべての線がその配置と矛盾しないように辺を選ぶと崩れにくい。思いつくままに線を足すと、ノードが想定と違う場所に置かれたり、斜めの線になったりする。

## 崩れの原因と対処

### 同じノードの同じ辺に、別々の線を付けない

1 つのノードの右の辺 (`R`) から、隣のノードへの線とグループの境界への線の 2 本を出したところ、片方の相手が反対側（左）に置かれてしまった。1 つの辺には 1 本の線だけを付け、4 つの辺を使い切ったら、配置を見直す。

### 複数のサービスから同じストレージへの線は、junction の「バス」にまとめる

縦に並んだ 5 つのサービスから、それぞれ DB へ `R --> L` の線を引くと、5 つとも DB と同じ高さにそろえる制約になり、成り立たない。junction を縦に並べ、サービスからはそこへ矢印なしの線でつなぎ、junction から DB へ矢印を出すと、1 本の幹にまとまってきれいに描けた。

```text
architecture-beta
    group app(server)[App] in cf
    service a(server)[A] in app
    service b(server)[B] in app
    service c(server)[C] in app
    junction j1 in app
    junction j2 in app
    junction j3 in app

    group store(database)[Storage] in cf
    service db(database)[DB] in store
    service files(disk)[Files] in store

    a:R -- L:j1
    b:R -- L:j2
    c:R -- L:j3
    j1:B -- T:j2
    j2:B -- T:j3
    j2:R --> L:db
    j3:R --> L:files
```

（`group cf` の行など、例に要らない部分は省いている）

### グループ全体へつなぐときは `{group}` を使う

`admin:L --> R:db{group}` のように、相手のノードの後ろに `{group}` を付けると、そのノードが入っているグループの枠に線がつながる。「この Worker はストレージ（DB とファイルの両方）を使う」のように、グループの中の複数のノードをまとめて指すときに使える。DB とファイルそれぞれへ junction で線を分けるより崩れにくかった。

### 1 つしかノードの入っていないグループは作らない

ノードを 1 つだけ入れたグループを、ほかのグループと同じ親グループの中に並べたところ、グループ同士が重なったり、そのノードへの線が斜めになったりした。グループをやめてノード 1 つにし、ラベルに名前を書くと（例: `管理画面 Worker`）、まっすぐ並んだ。

### 外のノードは、グループの長方形の外の位置に置く

グループの枠は、中のノードを囲む長方形になる。グループの外のノード（外部サービスなど）を、その長方形の範囲に入る行・列に置くと、外のノードが枠の中に描かれてしまった。外部サービスは、グループのいちばん外側の列より外（左端・右端の列）に並べる。

## ラベルの重なり

- ラベルはアイコンの下に出る。グループの真上に置いたノードは、ラベルがグループの上の枠線と重なった。同じノードをグループの真下に置くと、ラベルは重ならなくなった（ただしアイコンの上端は枠に近い）。
- 縦の線 (`T`・`B`) は、上のノードのラベルを横切る。避けられないので、気になる線は横の線にできる配置を考える。
- ラベルは幅に上限があり、長いと折り返す。空白のあるラベルは空白で、空白のない長い英単語（`NotificationWorkflow` など）は単語の途中で折り返した。短いラベルにして、詳しい説明は図の外（表など）に書く。

## 組み込みのアイコン

`cloud`・`database`・`disk`・`internet`・`server` の 5 つを使い、アイコンパックを読み込まずに描けた。利用者のブラウザーや外部の API クライアントは `internet`、外部の SaaS は `cloud`、Worker やサーバーは `server` にした。

## 描画して確かめながら直す

同じ入力からは毎回同じ画像が描かれた（2 回描いた PNG を `cmp` で比べて一致した）。そのため、手元で描画して画像を見ながら 1 か所ずつ直すのが速い。プロジェクトの依存に Playwright があれば、mermaid だけを作業用のディレクトリに入れて描画できる。

```sh
mkdir -p /path/to/work/mermaid
cd /path/to/work/mermaid
npm init -y
npm install mermaid@11
```

描画のスクリプト（`render.cjs`）。Playwright は、すでにあるプロジェクトの `node_modules` から読む。

```js
// 使い方: node render.cjs <図の .mmd> <出力の .png>
const { chromium } = require("/path/to/project/node_modules/playwright");
const fs = require("node:fs");
const [, , input, output] = process.argv;
const src = fs.readFileSync(input, "utf8");
const mermaidJs = "/path/to/work/mermaid/node_modules/mermaid/dist/mermaid.min.js";

(async () => {
  const browser = await chromium.launch();
  const page = await browser.newPage({ viewport: { width: 1800, height: 1400 } });
  await page.setContent('<!doctype html><html><body><div id="out"></div></body></html>');
  await page.addScriptTag({ path: mermaidJs });
  const result = await page.evaluate(async (code) => {
    window.mermaid.initialize({ startOnLoad: false });
    try {
      await window.mermaid.parse(code);
      const { svg } = await window.mermaid.render("d", code);
      document.getElementById("out").innerHTML = svg;
      return "ok";
    } catch (e) {
      return `error: ${e?.message ?? e}`;
    }
  }, src);
  console.log(result);
  if (result === "ok") {
    await (await page.$("#out svg")).screenshot({ path: output });
  }
  await browser.close();
})();
```

構文の誤りは `error:` に続けて表示される。描けた PNG を画像として開き、線の向き・重なり・折り返しを見る。
