# iOS アプリで、毎回変わるリフレッシュトークンを安全に扱う

使うたびに新しいものへ変わるリフレッシュトークン (ローテーション) では、前のトークンをもう一度送ると、サーバーが盗まれたものとみなしてログアウトさせることがある。アプリの作り方しだいで、利用者が何もしていないのにログアウトになる。SwiftUI と Apollo iOS 2.6 のアプリで作ったときの要点をまとめる (2027年1月、iOS 27.3 のシミュレータ)。

## 作り直しは同時に 1 つだけにする

`MainActor` のクラスに、動いている `Task` を 1 つ持たせて共有する。`await` の前に `renewal` を入れるため、同時に呼ばれても 2 つ目は同じ `Task` を待つ。

```swift
func renewedAccessToken(replacing oldToken: String) async throws -> String {
    guard let tokens else { throw LoginExpired() }
    // 断られた応答を待つあいだに、ほかの通信がもう作り直していた
    if tokens.accessToken != oldToken { return tokens.accessToken }
    if let renewal { return try await renewal.value }
    let task = Task {
        defer { renewal = nil }
        return try await renew(tokens.refreshToken)
    }
    renewal = task
    return try await task.value
}
```

- 断られたトークンを引数で受け取り、今のものと比べる。比べないと、遅れて届いた 401 のたびに作り直してしまう。
- 構造化されていない `Task` にすると、呼んだ画面が消えて取り消されても、作り直しは最後まで動く。途中でやめると、サーバーだけが新しいトークンに進む。
- 新しい 2 つのトークンは、1 つの JSON としてキーチェーンの 1 つの項目に保存する。別々に保存すると、片方だけ新しくなることがある。
- 待つあいだにログアウトしていたら、受け取ったトークンを保存しない。

## 応答の取りこぼしを減らす

サーバーが作り直した後に応答を受け取れないと、アプリには古いトークンだけが残る。前のトークンを数分だけ受け付けるサーバーなら、そのあいだに受け取り直せる。

- `beginBackgroundTask` で包み、アプリが裏に回っても少しのあいだ動かし続ける。終わったときと時間切れのときの両方で `endBackgroundTask` を呼ぶ。
- 通信のエラーなら、すぐにもう一度だけ送る。
- ログアウトにするのは `invalid_grant` のときだけにする。通信のエラー・429・5xx では、トークンを消さない。

これでも、受け取る前にアプリが終了させられた場合などは防げない。

## キーチェーンを読めないことと、ログインしていないことを分ける

iOS は、端末のロックを解除する前にアプリを用意しておくことがある。そのときのキーチェーンの読み取りは失敗する。`errSecItemNotFound` だけを「ログインしていない」とし、ほかの失敗は「まだわからない」状態にして、画面が見えたときに読み直す。この動きは実機では確かめておらず、読み取りの失敗をテストで再現しただけ。

`kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` にすると、バックアップから戻した別の端末にトークンが移らない。2 台で同じトークンを使って、片方がログアウトになるのを防げる。

## Apollo iOS 2 で、401 のときに送り直す

`HTTPInterceptor` の `next` は 2 回呼べる。`ResponseCodeInterceptor` より内側に置くと、401 がエラーになる前に見られる。

```swift
func intercept(request: URLRequest, next: NextHTTPInterceptorFunction) async throws -> HTTPResponse {
    let token = try await accessTokens.accessToken()
    let response = try await next(authorized(request, with: token))
    guard response.response.statusCode == 401 else { return response }
    let renewed = try await accessTokens.renewedAccessToken(replacing: token)
    return try await next(authorized(request, with: renewed))
}
```

書き込みも送り直してよいのは、サーバーが GraphQL を実行する前にログインを確かめて 401 を返す場合だけ。

## ブラウザの操作なしで、ログインを通しで確かめる

ブラウザを開く処理を「URL を受け取り、戻ってきた URL を返す関数」として渡す形にしておくと、テストでは `URLSession` で代わりができる。カスタムスキームへのリダイレクトは、`URLSessionTaskDelegate` の `willPerformHTTPRedirection` で受け取る。

このデリゲートを `async` の形でテストのターゲットに書くと、Swift コンパイラが落ちた (Xcode 27)。`completionHandler` を受け取る形にすると通った。
