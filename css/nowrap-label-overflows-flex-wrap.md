# 折り返す並びの中で、長い名前だけがはみ出す

`flex-wrap: wrap` の並びに「名前と値」を入れ、値が途中で折れないよう項目に `white-space: nowrap` を付けると、名前が短いあいだは問題なく見える。名前が利用者の自由な入力だと、入れ物の幅を超えた 1 つが折り返せずにはみ出す。`flex-wrap` は項目を次の行へ送るだけで、項目の中は折らないため。

折り返しを止めるのは値だけにし、項目は折り返せるようにする。

```css
.breakdown {
  display: flex;
  flex-wrap: wrap;
}

.breakdown > li {
  white-space: normal;
  overflow-wrap: anywhere;
}

.valueText {
  white-space: nowrap;
}
```

- `overflow-wrap: anywhere` は `break-word` と違い、項目の最小の幅の計算にも効く。区切りのない長い英数字でも、項目が入れ物の幅まで縮む
- 別の CSS Modules のクラスが付ける `nowrap` を打ち消すときは、クラス 1 つどうしだと、ファイルの読み込み順で勝ち負けが変わる。`.breakdown > li` のように詳細度を上げておく
- 見本には、入力できる長さの上限に近い名前を 1 つ入れ、幅 320px で見る
