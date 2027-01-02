# Xcode 27 の project.xcproj をコマンドで編集し、GitHub Actions でビルドする

2027年1月に、Xcode 27.3 で作ったプロジェクトで確かめた。

## 形式の違い

Xcode 27 で新しく作ったプロジェクトは、`.xcodeproj` の中に `project.pbxproj` ではなく `project.xcproj` を持つ。JSON に近い形式で、`pbxproj` よりずっと短い。

Xcode 26.6 では開けない。エラーは形式の違いではなく、ファイルがないことを言うため、原因に気づきにくい。

```text
xcodebuild: error: Unable to read project '<App>.xcodeproj' ...
Reason: Project ... cannot be opened because it is missing its project.pbxproj file.
```

## ターゲットを Xcode の画面を使わずに足す

新しい形式の書き方がわからないときは、`xcodebuild` に変換させると得られる。元のファイルを置き換えるため、写しで行う。

```sh
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
cp -R /path/to/App /tmp/conv && cd /tmp/conv
xcodebuild -project App.xcodeproj -convert-project pbxproj
# project.pbxproj を編集して、ターゲットを足す
xcodebuild -project App.xcodeproj -convert-project "Xcode Project"
xcodebuild -project App.xcodeproj -list
```

- 使える形式の名前は、間違った名前を渡すとエラーの中に一覧で出る
- 単体テストのターゲットは、`"product-type": "bundle.unit-test"`・`"test-host-target"`・`"dependencies"` を持つ形になった
- スキームのファイルを作らなくても、自動で作られるスキームに単体テストが入り、`xcodebuild test` で動いた（手元と CI の両方）

## GitHub Actions のランナー

- 2027年1月の時点で、`macos-latest` は macOS 26 で、入っている Xcode は 26 まで。上のエラーで落ちる
- `xcode-27` というラベルのランナーなら開ける。既定は Xcode 27.1 で、27.3 で作ったプロジェクトもビルドできた。公開リポジトリ向けの標準のランナーとして、GitHub のドキュメントの表に載っている
- ほとんど空のアプリでも、ビルドと単体テストで 7 分ほどかかった。手元では 1 分かからない
- シミュレータで動かすだけなら、署名の設定はいらない

## swift-format

Xcode に入っているため、追加のインストールなしで `xcrun swift-format lint --strict --recursive <dir>` が使える。既定の字下げは 2 文字で、Xcode のテンプレートの 4 文字と合わない。`.swift-format` で `indentation.spaces` を 4 にする。
