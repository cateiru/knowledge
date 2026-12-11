# ページを開いた直後にボタンを押すと、ハイドレーション前でダイアログが開かない

2026年12月に、Playwright と Next.js 16（`next dev`）、react-aria-components のボタンで見たもの。

## 起きたこと

VRT のテストで、ページを `page.goto()` で開いてすぐ、react-aria の `Button`（`onPress` でモーダルを開く）を押していた。CI でまれに、ボタンを押してもモーダルが開かず、次の確認が落ちた。

```text
Error: expect(locator).toBeVisible() failed
Timeout: 5000ms
Error: element(s) not found
```

アプリのコードを変えていない PR でも落ち、同じジョブを再実行すると通った。

## 原因

`page.goto()` は既定で `load` イベントまで待つが、そのときハイドレーションが終わっているとは限らない。ハイドレーションの前は、サーバーが返した HTML のボタンが見えていて押せるが、React のイベントハンドラーがまだ付いていないため、押しても何も起こらない。react-aria の `onPress` も同じ。

ランナーや開発サーバーが遅いときだけ、押すのがハイドレーションより先になる。

## 再現のしかた

クライアントの JS（`/_next/static/**`）の取得を遅らせ、HTML が届いた直後に押すと、毎回再現できた。

```ts
await page.route("**/_next/static/**", async (route) => {
  await new Promise((resolve) => setTimeout(resolve, 3_000));
  await route.continue();
});
await page.goto("/path/to/page", { waitUntil: "domcontentloaded" });
await page.getByRole("button", { name: "<ボタンの名前>" }).click();
// 1 回押すだけの書き方は、ここで element(s) not found になる
await expect(page.getByRole("dialog", { name: "<ダイアログの名前>" })).toBeVisible();
```

下の押し直すヘルパーに変えると、同じ条件で通った。

## 直し方：開くまで押し直す

押して出るもの（ダイアログ・メニュー・開いた中身など）が見えるまで、押し直す。

```ts
import { expect, type Locator } from "@playwright/test";

export async function pressUntilVisible(
  trigger: Locator,
  opened: Locator,
  { timeout = 1_000 }: { timeout?: number } = {},
) {
  await expect(async () => {
    if (!(await opened.isVisible()) && (await trigger.isVisible())) {
      await trigger.click({ timeout });
    }
    await expect(opened).toBeVisible({ timeout });
  }).toPass();
}
```

注意すること：

- 押す前に `opened` が見えていないかを確かめる。開いたあとにもう一度押すと、開閉の切り替え（折りたたみなど）では閉じてしまう。
- `trigger.isVisible()` が偽のときは押さない。送信中にボタンの名前が「発行中...」のように変わる・消えるあいだに押そうとすると、`click()` が制限時間なしで待ち続ける。
- `click()` にも `timeout` を付ける。送信中に無効（disabled）になったボタンを押そうとして、待ち続けないようにする。
- Server Action などで作成するボタン（招待の発行・作成フォームの送信など）は、押し直すと 2 つ作られる。押してから待つ時間を長め（5 秒など）にして、処理中に押し直さないようにする。
- フォームの送信も、`useActionState` に渡すのがクライアントの関数だと、ハイドレーションの前に送っても何も起こらない（Server Action を直接 `action` に渡したときのような、JS なしでの送信にならない）。

## 押し直さなくてよいもの

ハイドレーションが終わるまで `visibility: hidden` にしている要素（保存した開閉の状態を読むまで隠す折りたたみなど）は、Playwright の `click()` が見えるまで待つため、ハイドレーションの前に押されない。

## 押し直しでは直らないかもしれないもの

ラジオボタン・チェックボックスは、ハイドレーションの前に押すと、ブラウザーが `input` の選択だけを切り替える。React の状態は変わらないため、すでに選ばれたラジオボタンを押し直しても変化のイベントが起きず、押し直しで直るとは限らない（試してはいない）。これらは、先にハイドレーションが終わったと分かる操作（押し直しで開いたダイアログなど）のあとに押すか、別の待ち方を考える。

## 採らなかった方法

- ハイドレーションが終わった目印をアプリに足して待つ方法。画面のコードをテストのために変える必要があり、ストリーミングで後から届く部分（Suspense の中）は、ルートのハイドレーションのあとに別に進むため、目印だけでは足りないこともある（推測）。
- DOM の要素に React が付ける内部のプロパティ（`__reactProps$...`）を見て、その要素のハイドレーションを待つ方法。React の内部に頼るため見送った。
