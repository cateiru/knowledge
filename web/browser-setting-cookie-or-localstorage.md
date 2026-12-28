# テーマなどの表示の設定を、Cookie と localStorage のどちらに置くか

2026年12月に、サーバーで HTML を作るのをやめて画面を静的に配信するようにしたアプリで、テーマや文字の大きさの保存先を見直したときの記録。Safari の動きは WebKit の公式の説明で確かめたもので、実機では試していない。

## 結論

サーバーが値を使うなら Cookie、ブラウザだけが使うなら localStorage に置く。

- サーバーが `<html data-theme="dark">` のように、値を入れた HTML を返すなら Cookie が要る。localStorage はサーバーから読めない
- 静的な HTML を配信するなら、どちらに置いても `<head>` のスクリプトで読んで反映する。Cookie にする理由はなくなる。Cookie のままだと、使わない値がすべてのリクエストに付く

## Safari で消える条件の違い

「どちらも 7 日で消える」とまとめると間違える。数え始める時点が違う。

- JavaScript で書いた Cookie は、有効期限が 7 日に切り詰められる。サイトを毎日使っていても、書き直さなければ、書いてから 7 日で消える
- localStorage が消えるのは、Safari を使った日数で 7 日間、そのサイトを操作しなかったとき。使っている人の設定は残る
- サーバーの `Set-Cookie` で付けた Cookie は、どちらの対象にもならない（CNAME などでサードパーティの配信元を隠していると判定されたときを除く）
- ホーム画面に追加した Web アプリは、この 7 日の制限の対象外

このため、長く開かなかった人の設定も残したいときだけ、サーバーから付け直す Cookie のほうが有利になる。付け直しには、待つあいだの変更を失わない工夫も要る（[裏でサーバーに Cookie を付け直してもらうとき、待つあいだの変更を失わないようにする](cookie-reissue-race.md)）。

macOS の Safari で「Dock に追加」したときに Web アプリへ写されるのは Cookie だけで、localStorage は写されない。

## Cookie のまま残すもの

ブラウザで読み書きしている値でも、次のものは移さないほうがよい。

- セッションや OAuth の state。サーバーが確かめる値で、`HttpOnly` にして JavaScript から読めないようにする
- サーバーが始まりを知らせる状態。はじめてログインした人にだけ出す案内は、ログインの応答で Cookie を付けて伝える。進み具合だけを localStorage に移すと、1 つの状態が 2 か所に分かれ、ログアウトで消す処理も両方に要る

## 移すときの注意

次は設計として決めたことで、まだ実装していない。

- 移行のあいだは、localStorage・Cookie・既定の値の順に読む。localStorage にない値だけを Cookie から写すと、写すのを待つあいだに変えた設定を上書きしない
- `HttpOnly` の Cookie は JavaScript から読めないため、一度サーバーから `HttpOnly` なしで付け直してから写す
- プライバシーポリシーに、設定の保存に Cookie を使うと書いていないかを確かめる。書いてあれば、文面と動きが食い違う

## 参考

- [Full Third-Party Cookie Blocking and More（WebKit）](https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/)
- [Tracking Prevention in WebKit](https://webkit.org/tracking-prevention/)
- [News from WWDC23: WebKit Features in Safari 17 beta](https://webkit.org/blog/14205/news-from-wwdc23-webkit-features-in-safari-17-beta/)
