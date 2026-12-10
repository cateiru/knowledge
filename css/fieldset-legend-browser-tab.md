# fieldset の見出し（legend）をブラウザーのタブの形にする

チェックボックスの並びなどを囲む `fieldset` の見出しを、Chrome のタブのように「上の角は角丸、下の両端は凹の角丸（裾）で本体の上端へ滑らかにつながる」形にする方法。コントラストを上げる設定のときだけ、タブと本体を 1 つの形として縁取る場合も扱う。フォルダーの見出しのように、タブの左端を本体の左端と直線でつなぐ形も扱う。

以下は 2026年12月に Chromium（Playwright 1.65 のヘッドレスシェル）と Firefox 159 で確かめた内容。WebKit（Safari）では確かめていない。

## fieldset に面を描かず、中身を div で包む

`fieldset` に背景と縁取り（`box-shadow: inset 0 0 0 1px ...` など）を付けると、縁取りが見出しの文字を横切ることがある。`fieldset` の先頭に `legend` があると、`fieldset` の枠（border-box の上端）は `legend` の高さの中央を通るように下げられる。`border` なら `legend` のところで途切れるが、`box-shadow` や背景は途切れないためである。

そこで `fieldset` は背景も枠も持たない入れ物にし、中身を `div` で包んでそちらを面にする。`legend` は `fieldset` の最初の子のまま置くので、グループの名前（アクセシブルネーム）や `disabled` の働きは変わらない。

```html
<fieldset class="group">
  <legend class="legend">出力する記録</legend>
  <div class="body">
    <!-- チェックボックス・補足説明・エラー -->
  </div>
</fieldset>
```

`fieldset` の `border` と `padding` を 0 にすると、`legend` の下端のすぐ下から中身（`.body`）が始まる。`legend` に `position: relative` や `margin-inline` を付けても、`float` や `position: absolute` でなければ、`fieldset` の見出しとして扱われたまま（rendered legend のまま）になる。

## タブと裾の CSS

裾は `legend::after` 1 枚に、左右の裾とタブの真下をまとめて描く。円の中心を擬似要素の左上・右上の角に置いた `radial-gradient` で、円の外側だけを塗れば凹の角になる。

```css
.group {
  --radius: 16px;          /* 面の角の丸み */
  --tab-radius: 8px;       /* タブの上の角・裾の丸み */
  --bg: #f6f6f7;
  --outline: transparent;  /* コントラストを上げたときだけ色を入れる */
  --overlap: calc(1px + 1px); /* 縁取りの太さ + 1px */

  min-width: 0;
  margin: 0;
  padding: 0;
  border: 0;
}

.legend {
  position: relative;
  z-index: 1; /* 面より上に描き、::after の z-index: -1 をこの中に閉じ込める */
  /* 左の裾が面の角の丸みの終わりから始まるよう、角丸 + 裾の分だけずらす */
  margin-inline: calc(var(--radius) + var(--tab-radius));
  padding: 4px 12px 0;
  border-radius: var(--tab-radius) var(--tab-radius) 0 0;
  background: var(--bg);
  box-shadow: inset 0 0 0 1px var(--outline); /* 下の辺の線は ::after が塗りつぶす */
}

.legend::after {
  --in: calc(var(--tab-radius) - 0.5px);
  --edge: calc(var(--tab-radius) + 0.5px);
  --line-end: calc(var(--in) + 1px);
  --out: calc(var(--edge) + 1px);
  --flare-width: calc(var(--tab-radius) + 1px + 1px);
  --line: transparent var(--in), var(--outline) var(--edge),
    var(--outline) var(--line-end), transparent var(--out);
  --fill: transparent var(--in), var(--bg) var(--edge);

  content: "";
  position: absolute;
  z-index: -1; /* タブの背景・縁取りより上、見出しの文字より下 */
  inset-inline: calc(-1 * var(--tab-radius));
  bottom: calc(-1 * var(--overlap));
  height: calc(var(--tab-radius) + var(--overlap));
  background-image:
    radial-gradient(circle at 0 0, var(--line)),
    radial-gradient(circle at 100% 0, var(--line)),
    radial-gradient(circle at 0 0, var(--fill)),
    radial-gradient(circle at 100% 0, var(--fill)),
    linear-gradient(var(--bg), var(--bg));
  background-position: 0 0, 100% 0, 0 0, 100% 0, 50% 0;
  background-size:
    var(--flare-width) 100%,
    var(--flare-width) 100%,
    var(--flare-width) 100%,
    var(--flare-width) 100%,
    calc(100% - 2 * var(--tab-radius)) 100%;
  background-repeat: no-repeat;
}

.body {
  padding: 12px 16px 16px;
  border-radius: var(--radius);
  background: var(--bg);
  box-shadow: inset 0 0 0 1px var(--outline);
}
```

要点は次のとおり。

- 擬似要素の上端は面の上端より `--tab-radius` だけ上、下端は面の上端より `--overlap` だけ下に置く。円の中心が擬似要素の左上・右上の角になり、円はタブの側面（左右の端）と面の上端の両方に接する。
- 下へ伸ばした分（`--overlap`）で、タブの下にある面の上端の縁取りを塗りつぶす。
- 縁取りの線（円の半径 r から r + 1px）と塗り（半径 r より外）は別の層にする。1 つのグラデーションで「線の色 → 塗りの色」とすると、普段（縁取りが `transparent`）に線の位置が透明になり、背景が細く透けて見える。
- 色の切り替わりを 0.5px ずつ前後にずらして 1px の幅で変化させると、曲線のふちがなめらかになる（ふちを 1 点で切り替えるとギザギザになる）。
- `legend` に `z-index: 1` を付けて重ね合わせのまとまり（stacking context）を作ると、擬似要素の `z-index: -1` は `legend` の背景・`box-shadow` より上、見出しの文字より下に描かれる。そのため擬似要素が見出しの文字に重なっても文字は隠れない。
- 右の `margin-inline` も同じだけ空け、見出しが長くて折り返しても右の裾が面の右上の角に掛からないようにする。

## タブを少しだけ出し、見出しを面の中に入れる

上の形では、タブが見出しの高さの分（1 行で約 30px）だけ面から上へ出る。タブを 12px ほどだけ出し、見出しの文字を面の中に入れたいときは、面の上端を「タブの上端から一定の位置」に置く必要がある。見出しの高さは文字の大きさや折り返しで変わるので、`.body` を負のマージンで引き上げる方法では合わせられない。

そこで `fieldset` を 1 列の grid にし、面を `::before` で描いて、見出しの行と中身の行にまたがらせる。`legend` に `float` を付けると、`fieldset` の枠の上に載せる特別な配置（rendered legend）から外れ、普通の子要素として grid の行に置ける（grid の中では `float` そのものは効かない）。`fieldset` の最初の子の `legend` であることは変わらないので、グループの名前と `disabled` の働きはそのまま残る（Chromium と Firefox で、Playwright の `getByRole("group", { name })` と、`disabled` にした `fieldset` の中の入力欄が無効になることを確かめた）。

```css
.group {
  --tab-rise: 12px;                      /* タブが面の上端から出る高さ */
  --tab-radius: calc(var(--tab-rise) / 2); /* 上の角から裾まで途切れずにつなぐ */

  display: grid;
  grid-template-columns: minmax(0, 1fr);
  min-width: 0;
  margin: 0;
  padding: 0;
  border: 0;
}

/* 面。見出しの行の上端から --tab-rise だけ下げた位置から、中身の行の下端まで */
.group::before {
  content: "";
  grid-row: 1 / span 2;
  grid-column: 1;
  margin-top: var(--tab-rise);
  border-radius: var(--radius);
  background: var(--bg);
  box-shadow: inset 0 0 0 1px var(--outline);
}

.legend {
  float: inline-start;
  grid-row: 1;
  grid-column: 1;
  justify-self: start;
  position: relative;
  z-index: 1;
  /* そのほかはタブの CSS と同じ */
}

.legend::after {
  /* 裾の円の中心を、面の上端より裾の丸みの分だけ上に置き、見出しの下端まで覆う */
  top: calc(var(--tab-rise) - var(--tab-radius));
  bottom: calc(-1 * var(--overlap));
  /* そのほか（背景の層）は上と同じ */
}

.body {
  grid-row: 2;
  grid-column: 1;
  padding: 8px 16px 16px; /* 面は ::before が描くので、背景は持たない */
}
```

- 裾の擬似要素は、面の上端より上（裾の部分）から見出しの下端までを 1 枚で覆う。面の中に入ったタブの縁取り（左右と下の辺）と、タブの下にある面の上端の縁取りを、まとめて塗りつぶすためである。
- タブの角と裾の丸みを、出る高さのちょうど半分にすると、上の角の丸みが終わったところから裾の丸みが始まり、縦の直線のない S 字でつながる。丸みのほうが大きいと、2 つの曲線が重なって形が崩れる。
- 強制カラーでは `fieldset` が rendered legend を持たなくなるので、枠は見出しのところで途切れず、見出しは枠の内側に入る。

## フォルダーの見出しの形にする（左端を直線でつなぐ）

タブを面の左上に寄せ、タブの左端と面の左端を一続きの直線にする形（フォルダーの見出しの形）にもできる。裾は右だけになる。

- 面は中身の `div` に描き、左上だけ角を丸めない（`border-radius: 0 16px 16px`）。タブの左上を面の角と同じ丸みにする。
- `legend` は左の余白を 0 にし、右だけ「面の角の丸み＋裾の丸み」を空ける。見出しが長くても、裾が面の右上の角の丸みに掛からない。
- 裾の擬似要素は、タブの下端の帯として「裾の丸み＋はみ出しの分」の高さだけにし、タブの下端の縁取りと、その下の面の上端の縁取りを塗りつぶす。

```css
.legend {
  margin: 0 calc(var(--radius) + var(--tab-radius)) 0 0;
  border-radius: var(--radius) var(--tab-radius) 0 0;
  /* そのほかは上と同じ */
}

.legend::after {
  /* --flare-* は上と同じ */
  content: "";
  position: absolute;
  z-index: -1;
  left: 0;
  right: calc(-1 * var(--tab-radius));
  bottom: calc(-1 * var(--overlap));
  height: calc(var(--tab-radius) + var(--overlap));
  background-image:
    radial-gradient(circle at 100% 0, transparent var(--flare-in), var(--outline) var(--flare-edge), var(--outline) var(--flare-line-end), transparent var(--flare-out)),
    linear-gradient(var(--outline), var(--outline)), /* 左端の縁取り */
    radial-gradient(circle at 100% 0, transparent var(--flare-in), var(--bg) var(--flare-edge)),
    linear-gradient(var(--bg), var(--bg));
  background-position: 100% 0, 0 0, 100% 0, 1px 0;
  background-size: var(--flare-width) 100%, 1px 100%, var(--flare-width) 100%, calc(100% - var(--tab-radius) - 1px) 100%;
  background-repeat: no-repeat;
}

.body {
  border-radius: 0 var(--radius) var(--radius);
  background: var(--bg);
  box-shadow: inset 0 0 0 1px var(--outline);
}
```

左端の縁取り（`1px` の `linear-gradient`）を帯にも描き、塗りはその内側から始めるのが要点である。

- 塗りを帯の左端から始めると、タブと面の継ぎ目（帯の高さの分）だけ左端の縁取りが消える。
- 帯を縁取りの幅だけ右へずらしても、1.25 倍・1.5 倍などの端数の倍率では、縁取りの線の半端な画素の上に塗りが掛かり、継ぎ目だけ線が薄くなる。
- 帯にも同じ線を描くと、どの倍率でも左端の線の各行が同じ濃さになった（1〜3 倍で確かめた）。

右肩と付け根（凹の角）の丸みは、2 つの合計がタブの高さに収まる大きさにする。

- 14px の太字の見出しに上 4px の余白を付けたタブ（高さ約 30px）では、右肩と付け根をどちらも 12px（合計 24px）にすると、間に短い直線を挟んで S 字につながった。
- 付け根を 16px にすると右肩（16px）との合計 32px がタブの高さを超え、2 つの曲線が約 2.5px 重なる。画素の上では段差は出なかったが、付け根の丸みが大きく見えた。
- 8px では付け根が小さく、角張って見えた。

## タブの縁取りを border で描くと、端数の倍率で線がはみ出す

最初はタブの縁取りを `border: 1px solid ...; border-bottom: 0` で描き、左右の裾を別々の擬似要素にしていた。すると、画面の倍率が 1.5 倍・1.75 倍のときだけ、`legend` の下端の 1 行下（裾の外）に、左右の端から数 px の薄い横線が出た。等倍・2 倍・3 倍では出なかった。

`border` の色を透明にすると消え、裾の擬似要素を消すと残ったので、`legend` の `border` の描画が下端の外へ 1 行はみ出していた（Chromium の画素の丸めによるものと考えているが、原因までは確かめていない）。

次の 2 つで、どの倍率でも消えた。

- タブの縁取りを `border` ではなく `box-shadow: inset 0 0 0 1px ...` にする（面の縁取りとも描き方がそろう）。
- 裾を 1 枚にまとめ、`legend` の下端より 1px 以上下まで伸ばして、はみ出す行ごと上から塗る（上の CSS の `--overlap` の `+ 1px`）。

`border` をやめたことで、`left: 100%` などの位置の基準（padding box）が border の幅だけずれる問題もなくなる。絶対配置の擬似要素の位置は border の内側から測られるため、`border` があると裾が 1px 内側にずれ、タブの側面の線と裾の曲線の継ぎ目が段になっていた。

## 強制カラー（Windows のハイコントラスト）では枠で囲む

強制カラー（`forced-colors: active`）では、`box-shadow` は `none` になり、`url()` でない `background-image`（グラデーション）も消える。上の縁取りはすべて消えるので、このときだけ `fieldset` に実線の枠を付ける。`fieldset` の `border` はブラウザー標準どおり `legend` のところで途切れる。

```css
@media (forced-colors: active) {
  .group {
    border: 1px solid CanvasText;
    border-radius: var(--radius);
  }
}
```

Playwright では `await page.emulateMedia({ forcedColors: "active" })` で見た目を確かめられる。

## 確かめ方

継ぎ目の線の途切れ・はみ出しは倍率によって出たり出なかったりするので、`deviceScaleFactor` を 1・1.25・1.5・1.75・2・3 と変えて、継ぎ目の画素の値を確かめた。方法は [Playwright でスクリーンショットの画素の値を読む](../playwright/read-screenshot-pixels.md) を参照。
