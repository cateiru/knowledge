# Auth0 のログイン画面の見た目を、無料プランのままテーマで変える（OpenTofu）

Auth0 の New Universal Login のログイン画面を、自分のアプリのデザインに合わせようとしたときのメモ（2026年12月）。
テナントは無料プラン（Free）で、設定は OpenTofu の Auth0 のプロバイダ（`auth0/auth0` の 1.64.0）で管理している。
結論は、テーマ（`auth0_branding_theme`）で色・角丸・文字の大きさ・ロゴを変え、ページテンプレートと文言の変更は見送った。

apply して、画面の見た目まで確かめた（下の「apply したあとの見た目」）。

## 見た目を変える方法と、無料プランで使えるか

| 方法 | 変えられるもの | 無料プラン |
| --- | --- | --- |
| テーマ（`auth0_branding_theme`。`/api/v2/branding/themes`） | 色・角丸・枠の太さ・影・文字の大きさと太さ・フォントの URL・ロゴ・背景 | 使える（下の Auth0 の回答） |
| ページテンプレート（`auth0_branding` の `universal_login`） | ページの HTML（Liquid）。CSS も足せる | カスタムドメインが必須 |
| 文言（`auth0_prompt_custom_text`） | 画面ごとの見出し・説明・ボタンの文字 | クレジットカードの確認が要るという報告がある |
| ブランディング（`auth0_branding`。`/api/v2/branding`） | 主の色・背景の色・ロゴ・favicon | テーマと重なるので使わなかった |

- テーマについては、2025年2月の Auth0 Community で、Auth0 の人が「`/api/v2/branding/themes/{themeId}` は無料プランで使える」と答えている（[スレッド](https://community.auth0.com/t/terraform-getting-payment-required-for-auth0-branding/182598)）。同じスレッドでは、`auth0_branding` が無料プランで `402 Payment Required` になる原因を、読み取りでページテンプレートの API（`/api/v2/branding/templates/universal-login`。有料のみ）を呼ぶためと説明していた。2026年12月時点のプロバイダの main の実装では、テンプレートの読み取りの 402・404 を無視するようになっている（ソースを読んだだけで、無料プランでは試していない）
- ページテンプレートは、[ドキュメント](https://auth0.com/docs/customize/login-pages/universal-login/customize-templates)に「カスタムドメインを設定する必要がある」とある。[料金表](https://auth0.com/pricing)では無料プランにもカスタムドメインが 1 つ含まれるが、「クレジットカードの確認が要る」という注記がある。カスタムドメインにすると、アプリの設定の Auth0 のドメインも変わる
- 文言は、2024年の Auth0 Community で「無料プランでは、クレジットカードの確認をしてから設定できる」という話が出ている。ドキュメントと料金表には、プランの条件が書かれていない
- 料金表の無料プランの「Customize Signup & Login」は Not available だった。テーマは「Configurable Login Experience」（全プランで Included）に入ると考えた（推測）

テナントを作ってしばらくは有料の機能を試せる期間がある。その間に設定できても、期間が終わると効かなくなるものがあるため、無料プランで使えると書かれているテーマだけにした。

## テーマで決められること・決められないこと

- ライト・ダークを切り替えられない。端末がダークテーマでも、テーマの色で出る。切り替えるには、ページテンプレートで CSS を書くことになる
- フォントは、WOFF などのフォントの URL（`font_url`）を 1 つ指定するだけ。CSS の `font-family` のようなフォントの並びは書けない。指定しなければ、Auth0 の既定の並び（`-apple-system`・`BlinkMacSystemFont`・`Roboto`・`Helvetica` など）になり、日本語は端末の文字で出る
- 文字の大きさは、基準（`reference_text_size`、12〜24px）に対する割合（%）で書く。15px にするなら、基準 16px の `93.75`
- 値の範囲がある。たとえば `button_border_radius` は 1〜10、`input_border_radius` は 0〜10、`widget_corner_radius` は 0〜50、見出し（`title`）の大きさは 75〜150（%）
- テーマはテナントに 1 つで、すべてのアプリケーションのログイン画面に効く。開発用のアプリケーションを分けていても、見た目は同じになる

項目とその範囲は、手元でプロバイダのスキーマを出すと確かめられる。`init` 済みのディレクトリで、認証情報なしで動く。

```sh
tofu providers schema -json > schema.json
jq '.provider_schemas[].resource_schemas.auth0_branding_theme.block' schema.json
```

## テーマを書く

```hcl
resource "auth0_branding_theme" "this" {
  display_name = "<アプリ名>"

  colors {
    primary_button           = "#2e3142"
    primary_button_label     = "#ffffff"
    base_focus_color         = "#9a4b13"
    links_focused_components = "#9a4b13"
    widget_background        = "#f7f7f7"
    # ほかの色も同じように書く。書かなかった色は Auth0 の既定値（紫など）になる
  }

  borders {
    button_border_radius = 8
    input_border_radius  = 8
    widget_corner_radius = 16
    show_widget_shadow   = false
  }

  fonts {
    reference_text_size = 16

    title {
      bold = true
      size = 125
    }
  }

  page_background {
    background_color = "#ffffff"
  }

  widget {
    logo_url    = "https://<アプリのホスト名>/icons/icon-192.png"
    logo_height = 64
  }
}
```

`colors`・`borders`・`fonts`・`page_background`・`widget` は必須のブロック。`fonts` の中の `title`・`body_text` などのブロックも、1 つずつ必須になっている。
`identifiers`（ログインの識別子の出し方）は書かなくてよく、plan では `known after apply` になった。
空の文字列（`font_url = ""` など）は、書いても plan に出なかったので書かないことにした。

最初の plan は `Plan: 1 to add, 0 to change, 0 to destroy.` になった。

## apply したあとの見た目

apply すると、ログイン画面はすぐにテーマの色・角丸・文字の大きさで出た。開発用のアプリケーションの `/authorize` を、幅 1280px と 390px で撮って確かめた。
思ったとおりにならなかった点が 2 つある。

- 狭い画面（幅 390px）では、面（widget）が画面いっぱいに広がる。面の色（`widget_background`）が画面全体の背景になり、`page_background` の色は見えない。面を灰色、背景を白にしてカードのように見せたかったが、スマホでは画面全体が灰色になった
- 入力欄を選ぶ（フォーカスする）と、ラベルが枠の上に移る。このときラベルの背景は、入力欄の色（`input_background`）のまま。面と入力欄の色を変えると、枠の上に入力欄の色の小さな四角が見える。面と入力欄を同じ色にすれば出ない。白（`#ffffff`）と `#f7f7f7` の差では、拡大しないとほとんど分からなかった

どちらもテーマの項目では変えられない。気になるなら、面を入力欄と同じ色にして、`colors.widget_border` と `borders.widget_border_weight` で枠を付けるとよさそう（試していない）。

画面の下には、テーマを作る前と同じく Auth0 のマークが出た。

## デザイントークンを 16 進数で書き写す

テーマには CSS の変数を書けないので、アプリのデザイントークンの色を 16 進数で書き写した。
`color-mix(in srgb, <色> 62%, <背景>)` のように作っている色は、背景（白）に混ぜた値をチャンネルごとに計算して丸めた。

```text
各チャンネル = round(色 × 割合 + 背景 × (1 - 割合))
```

トークンを変えたときに写し忘れないよう、アプリのテスト（Vitest）で、トークンの CSS と `.tf` の値を読んで一致を確かめた。
`.tf` には `locals` に色をまとめて書き、テストは正規表現でその `locals` だけを読む。

## 今の画面を確かめる

変える前の画面は、開発用のアプリケーション（コールバック URL が `localhost`）の `/authorize` を Playwright で開いて撮った。
本番のアプリケーションを使わずに済む。

```text
https://<テナントのドメイン>/authorize?response_type=code&client_id=<開発用の Client ID>&redirect_uri=http%3A%2F%2Flocalhost%3A3000%2Flogin%2Fcallback&scope=openid%20email&connection=email&state=<適当な文字列>&code_challenge=<S256 の値>&code_challenge_method=S256
```

- パスワードレスの `email` 接続を `connection=email` で開くと、Identifier First では `/u/login/identifier`（`login-id` の画面）に移った
- 言語を日本語だけにしたテナントの既定の文言は、見出しが「ようこそ」、説明が「<アプリケーション名> を使用するには <テナントの表示名> にログインしてください。」だった。アプリケーション名とテナントの表示名が同じだと、同じ名前が 2 回出る
- 説明の下に「アカウントが未登録ですか？ サインアップ」のリンクも出る。メールのコードではログインと登録が同じ手順でも、このリンクは出る
- テーマを作る前のページの色は、ブランディング（`/api/v2/branding`）の `colors` の値で、`<style id="custom-styles-container">` に難読化されたクラス名で書かれていた。Auth0 の CSS は `--primary-color`・`--widget-background-color` などの CSS 変数も使っている。ただし、テーマのどの項目がどの変数になるかは公開されていないので、HTML を書き換えて仕上がりを再現するのはやめた
