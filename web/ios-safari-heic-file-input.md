# iPhone の Safari で、写真の選択欄から HEIC が届くか JPEG が届くか

`<input type="file">` の `accept` の書き方で、iPhone の写真（HEIC）が JPEG に変換されて届くかが変わる。HEIC を受け付けないサービスで `accept="image/*"` にしていると、HEIC がそのまま届いて断ることになる。2026年12月に WebKit の報告を読んで調べた。**実機では確かめていない。**

## WebKit の動き

- 以前の iOS は、HEIC をいつも JPEG に変換していた。2024 年 1 月の変更で、**形式を絞っていて、そこに HEIC がないときだけ**変換するようになった（[WebKit 267277](https://bugs.webkit.org/show_bug.cgi?id=267277)）
- `accept="image/jpeg,image/*"` のように `image/*` を含むと、変換されないという報告がある（[WebKit 273444](https://bugs.webkit.org/show_bug.cgi?id=273444)）
- `accept="image/*,image/heic"` では、逆に PNG・JPEG が HEIC に変換されるという不具合があった（[WebKit 303803](https://bugs.webkit.org/show_bug.cgi?id=303803)、修正済み）

## 使い分け

| やりたいこと | `accept` |
| --- | --- |
| HEIC を受け付けず、JPEG でもらう | `image/jpeg,image/png,image/webp,image/gif` のように、受け付ける形式だけを並べる |
| HEIC のまま受け取る | `image/*`。サーバーで HEIC の判定と、表示用の画像への変換が要る |

- 形式を並べると、Android での写真の選び方（カメラの選択肢など）が変わる可能性がある。実機で確かめてから変える
- 変換されるかどうかによらず、サーバーでは拡張子や `Content-Type` ではなく、先頭のバイトで形式を判定する
