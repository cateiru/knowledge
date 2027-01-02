# knowledge

作業の中で得た知識のメモ。

## Arch Linux

- [ルートパーティションの容量を空ける](arch-linux/disk-cleanup.md)
- [メモリを空ける（tmpfs の /tmp が RAM とスワップを使っていた）](arch-linux/memory-cleanup.md)
- [pacman と yay でシステムを更新する](arch-linux/system-update.md)
- [yay で AUR のパッケージを入れる (Google Chrome を例に)](arch-linux/install-aur-package.md)
- [Mackerel の CLI (mkr) を入れる](arch-linux/install-mkr.md)
- [パッケージ更新時のサプライチェーンの確認](arch-linux/supply-chain.md)
- [systemd で Android Emulator を止めると、netsimd の同時終了で終了時にクラッシュする](arch-linux/android-emulator-systemd-shutdown-crash.md)

## Cloudflare

- [Cloudflare Worker Previews をプレビュー専用のリソースで使う](cloudflare/worker-previews.md)
- [Astro の静的出力を、コードを持たない Worker で配信する](cloudflare/astro-static-site-on-workers.md)
- [Workers Builds で pnpm モノレポのサブパッケージの Worker をデプロイする](cloudflare/workers-builds-monorepo.md)
- [D1 の batch でまとめて削除する処理を sql.js でテストする](cloudflare/d1-batch-delete-sqljs-test.md)
- [外部キーのない参照先が論理削除される競合を、文の中の条件で防ぐ](cloudflare/d1-polymorphic-soft-delete-race.md)
- [D1 の batch で、「まだ終えていないときだけ」状態を変えて書き込む](cloudflare/d1-batch-guarded-state-transition.md)
- [D1 で、列の値が変わったときだけ、変わった値を履歴に残す](cloudflare/d1-log-value-only-when-changed.md)
- [ほかの行から参照されているデータに「アーカイブ」を足す（D1 と Drizzle）](cloudflare/d1-archive-referenced-rows.md)
- [D1 で、すべてのユーザーへの通知を 1 つの batch で 1 回だけ作る](cloudflare/d1-broadcast-to-all-users.md)
- [D1 のマイグレーションを本番に手動で適用する](cloudflare/d1-remote-migrations.md)
- [D1（SQLite）の JSON 列から、特定のキーだけを外す](cloudflare/d1-json-remove-key.md)
- [ゾーンのキャッシュ状態をコマンドラインから集計する](cloudflare/cache-status-analytics.md)
- [Workers の静的アセットを http から https へ転送する（Always Use HTTPS）](cloudflare/always-use-https.md)
- [Cloudflare Web Analytics が送る情報を確かめる](cloudflare/web-analytics-sent-data.md)
- [静的なサイトに Cloudflare Web Analytics のビーコンを手で埋め込む](cloudflare/web-analytics-manual-embed.md)
- [D1 のバインドパラメーターの上限（100 個）を超えて 500 になる](cloudflare/d1-bound-parameter-limit.md)
- [D1 で、6 個以上の SELECT を UNION ALL でつなげる](cloudflare/d1-compound-select-limit.md)
- [D1（SQLite）で、相関サブクエリの IN が件数の 2 乗の行を読む](cloudflare/d1-correlated-in-vs-exists.md)
- [D1 で、求めた結果を「元のデータが変わるまで」残す（トリガーで番号を増やす）](cloudflare/d1-trigger-invalidated-cache.md)
- [「日本時間の数字を UTC として保存した日時」と実際の UTC の日時を、1 つの順に並べる](cloudflare/d1-sort-naive-and-real-utc.md)
- [ダッシュボードでシークレットを変えると、プレビューのコードが本番に出ることがある](cloudflare/secret-edit-deploys-latest-uploaded-version.md)
- [ハッシュで保存していたメールアドレスを、平文の列へ段階的に移す](cloudflare/d1-hashed-email-to-plain-column.md)
- [Drizzle の D1 の batch で、同じ列名を JOIN した SELECT の値が入れ替わる](cloudflare/drizzle-d1-batch-duplicate-columns.md)
- [Vitest の中から Miniflare の D1 を使い、テスト用の DB との違いを確かめる](cloudflare/miniflare-d1-in-vitest.md)
- [Drizzle で同じテーブルを 2 回 JOIN する](cloudflare/drizzle-join-same-table-twice.md)
- [Drizzle の select に書いた相関サブクエリで、外側の列の表名が消える](cloudflare/drizzle-correlated-subquery-column-prefix.md)
- [D1 の明細から、日ごとに足して月ごとに平均する（Drizzle の 2 段の集計）](cloudflare/drizzle-monthly-average-from-daily-totals.md)
- [運用スクリプトから D1 を Drizzle で読み書きする（wrangler d1 execute をやめる）](cloudflare/scripts-d1-drizzle-get-platform-proxy.md)
- [Workers のカスタムドメインを wrangler の routes で付け替える](cloudflare/workers-custom-domain-switch.md)
- [Access のアプリケーションを cf コマンドで安全に書き換える](cloudflare/access-applications-cf-cli.md)
- [Hono の API と Vite の React SPA を 1 つの Worker で配信する](cloudflare/workers-hono-api-vite-spa.md)
- [Workers の静的アセットで SPA を配信するとき、ない JS に HTML を返さない](cloudflare/spa-missing-assets-404.md)
- [Workers で大きな zip を R2 へ少しずつ書き出す](cloudflare/workers-streaming-zip-to-r2.md)
- [next dev（getPlatformProxy）では、同じ Worker の Workflow を呼べない](cloudflare/workflows-get-platform-proxy.md)
- [postgres.js v4 を OpenNext と Hyperdrive で使うときは workerd 版をバンドルさせる](cloudflare/postgres-js-v4-hyperdrive-workerd.md)
- [Workers Rate Limiting のバインディングで、短時間の大量のリクエストを止める](cloudflare/workers-rate-limiting.md)
- [Tail Worker で Workers のログを Mackerel のログ（OTLP）に送る](cloudflare/tail-worker-to-mackerel-otlp.md)
- [Cloudflare Access で守った Worker で、操作した人を JWT から読む](cloudflare/access-jwt-in-worker.md)
- [既存の Cloudflare の構成を Terraform に取り込む（cloudflare provider v5）](cloudflare/terraform-import-existing.md)
- [Cloudflare の Resource Tagging のタグを OpenTofu で付ける](cloudflare/resource-tagging-opentofu.md)
- [vinext のプロジェクトを wrangler から cf に移す](cloudflare/vinext-wrangler-to-cf.md)
- [Cloudflare Email Service の SMTP から Auth0 のメールを送る](cloudflare/email-service-smtp-for-auth0.md)
- [Workers の定期実行から、お知らせのメールを二重に送らずに送る](cloudflare/workers-send-email-digest.md)
- [React Email のテンプレートを Workers で HTML にして、Email Service で送る](cloudflare/react-email-on-workers.md)
- [Cloudflare Containers の Go サーバーから D1 を使う](cloudflare/containers-go-d1-gateway.md)
- [D1 を使う Go の DB ライブラリを選ぶ（ent・sqlc・bun）](cloudflare/go-sql-library-for-d1.md)
- [Cloudflare Containers を Durable Object から動かすときのハマりどころ](cloudflare/containers-durable-object-pitfalls.md)
- [今ある TypeScript のアプリに、GraphQL Yoga と Pothos で GraphQL を足す](cloudflare/graphql-yoga-pothos-existing-app.md)
- [D1 で、複数の親の子を 1 ページずつ、カーソルで 1 つの文で読む](cloudflare/d1-keyset-page-per-parent.md)
- [D1 で、一覧の並べ替えを 1 つの UPDATE 文で保存する](cloudflare/d1-reorder-rows-with-json-each.md)
- [D1（SQLite）で「最近はじめて記録したもの」を、古い記録をたどらずに読む](cloudflare/d1-first-seen-recently.md)
- [D1（SQLite）で、最近の期間の全件と、それより前の N 件を、親ごとに 1 つの文で読む](cloudflare/d1-range-plus-earlier-rows.md)

## Auth0

- [Auth0 を Web アプリのログイン（OIDC の IdP）にする](auth0/oidc-idp-for-web-app.md)
- [既存の Auth0 の設定を OpenTofu に取り込む](auth0/opentofu-import-existing-tenant.md)
- [Auth0 の無料プランでのメールの文面・言語と、Custom Email Provider での確かめ方](auth0/free-plan-emails.md)
- [Auth0 のログイン画面の見た目を、無料プランのままテーマで変える（OpenTofu）](auth0/universal-login-theme-opentofu.md)
- [アカウントの削除のときに、アプリから Auth0 のユーザーを消す](auth0/delete-user-from-app.md)

## Terraform・OpenTofu

- [Terraform とプロバイダのバージョンを固定して、取得物をハッシュで照合する](terraform/pin-versions-supply-chain.md)
- [Terraform で書いた設定を OpenTofu に移す（ロックファイルを引き継ぐ）](terraform/migrate-to-opentofu.md)

## AWS

- [S3 のライフサイクルで消す置き場は、タグではなくプレフィックスで指定する](aws/s3-lifecycle-prefix-instead-of-tags.md)
- [CDK の assertions で、配列の一部の要素を部分一致で確かめる](aws/cdk-assertions-arraywith-objectlike.md)

## Claude Code

- [Claude Code に作業の知識を毎回書き留めさせる](claude-code/knowledge-recording.md)
- [Claude Code のメモリを、リポジトリの文書に移して共有する](claude-code/move-local-memory-to-repo.md)
- [バックグラウンドのコマンドの「完了」の通知が、終わる前に届くことがある](claude-code/background-task-early-notification.md)
- [本番サーバーの Claude Code にデプロイを頼み、問題が出たら直して頼み直す](claude-code/delegate-deploy-to-server-session.md)
- [Claude Code の Remote Control を、すべてのセッションで有効にする](claude-code/remote-control-always-on.md)
- [codex プラグインの broker は、親が 1 でも孤児とは限らない](claude-code/codex-plugin-broker-not-orphan.md)
- [実装の前に、Codex に設計を読み取り専用で見てもらう](claude-code/codex-exec-design-review.md)

## Next.js

- [フォームを保存したあと、遷移先のページで確認のダイアログを出す](nextjs/confirm-dialog-after-submit.md)
- [form action で保存すると react-aria のチェックボックスや入力欄が元に戻る](nextjs/react-aria-checkbox-form-reset.md)
- [RSC リクエストの `_rsc` 検証と CDN の Vary の関係](nextjs/rsc-cache-busting-and-cdn-vary.md)
- [Server Action のあとに遷移しても、共有のレイアウトが描き直されない](nextjs/shared-layout-stale-after-replace.md)
- [全ページの title を「ページ名 | サイト名」にそろえる](nextjs/page-title-template.md)
- [サーバーの入力エラーを表示した react-aria の入力欄で、直しても送信できない](nextjs/react-aria-server-validation-resubmit.md)
- [折りたたんだ中の必須の入力欄が空のとき、開いてからフォーカスする](nextjs/required-field-in-collapsed-panel.md)
- [react-aria-components の ComboBox でタグの入力欄（TagInput）を作る](nextjs/react-aria-tag-input.md)
- [Next.js と @opennextjs/cloudflare は一緒に上げる](nextjs/opennext-next-version-pairing.md)
- [OpenNext（Cloudflare Workers）の Worker で onRequestError を使う](nextjs/opennext-on-request-error.md)
- [App Router で 404・500 のエラーページを作る](nextjs/error-pages.md)
- [メンバー限定の画像を、招待された人にだけ招待のトークンで見せる](nextjs/invite-token-scoped-media.md)
- [別のページから、フォームに初期値を入れた状態で開く](nextjs/prefill-form-from-url.md)
- [Server Action に 429 などのエラーを返したとき、クライアントに届くメッセージ](nextjs/server-action-error-response.md)
- [ログインが必要なアプリで、一部のページだけをクローラーに読ませる](nextjs/robots-sitemap-login-required-app.md)
- [next dev を起動すると、AGENTS.md に節が書き足される](nextjs/next-dev-agent-upgrade-agents-md.md)
- [ページを移動するとき、一覧のアイコンを移った先の見出しまで動かす](nextjs/view-transition-shared-element.md)
- [削除ボタンを詳細ページから編集ページへ移すときに確かめること](nextjs/move-delete-button-to-edit-page.md)
- [ホームのページをなくして、一覧をトップにするときに確かめること](nextjs/remove-home-page.md)
- [ログインが必要なアプリの画面を静的に配信するとき、Next.js の代わりを選ぶ](nextjs/replace-with-react-router-spa.md)
- [next dev が、何も開いていないのにメモリを使い切って落ちる](nextjs/turbopack-dev-cache-out-of-memory.md)

## React Router

- [Next.js の App Router から React Router の SPA に移すときの進め方とハマりどころ](react-router/migrate-from-next-app-router.md)
- [React Router の SPA で、開発サーバーでは出ずに本番のビルドでだけ起きる違い](react-router/spa-dev-and-production-differences.md)

## GraphQL

- [Pothos の builder を共有すると、next dev でファイルを変えたときに型の重複エラーになる](graphql/pothos-next-dev-duplicate-types.md)
- [GraphQL Yoga を Cookie 認証のアプリに置くときに、変えておく既定の動き](graphql/yoga-security-defaults.md)
- [GraphQL Code Generator で、画面に要るクエリだけをブラウザに送る](graphql/codegen-string-documents-per-file.md)
- [Server Action の操作を GraphQL にそろえるときに決めておくこと](graphql/server-action-to-graphql.md)
- [GraphQL の読み取りで、副作用を 1 回のリクエストに 1 回だけ行う](graphql/request-scoped-side-effect.md)
- [Graphcache で、書き込みの後に古い一覧が残らないようにする](graphql/graphcache-updates-completeness.md)
- [Graphcache で union を読むと、読んだデータがすべて null になる](graphql/graphcache-possible-types.md)
- [Pothos で、1 つの定義から一部だけを公開するスキーマを作る](graphql/pothos-restricted-public-schema.md)
- [GraphiQL を、CDN を使わずに自分のサイトから配信する](graphql/self-host-graphiql.md)
- [条件で出し分けるカードを、数百種類まで増やせる形で GraphQL から返す](graphql/many-rule-based-cards.md)

## Nivo

- [Nivo の ScatterPlot で、日ごとの列に時刻の点を並べる](nivo/scatterplot-daily-columns.md)
- [Nivo のグラフで期間を絞り込んだとき、同じデータの点・線をつなげて動かす](nivo/keyed-transitions-on-period-change.md)

## シェル

- [find の -path に角括弧を含むディレクトリ名を書くと、一致しない](shell/find-path-brackets.md)
- [pkill -f が、自分を実行しているシェルまで止めてしまう](shell/pkill-matches-own-shell.md)
- [zsh で、変数に入れたコマンドが「command not found」になる](shell/zsh-variable-command-no-word-splitting.md)
- [zsh で、既存のファイルへのリダイレクトや cp・rm が止まる](shell/zsh-noclobber-cp-interactive.md)
- [zsh で grep の --include=*.tsx が「no matches found」になり、検索が空振りする](shell/zsh-grep-include-nomatch.md)
- [zsh で git show $SHA:src/... のパスが欠ける](shell/zsh-variable-colon-modifier.md)

## Docker

- [sudo を使わずに、コンテナが root で作ったファイルを消す](docker/remove-root-owned-files.md)
- [node の slim イメージで wrangler dev（workerd）が起動しない](docker/node-slim-ca-certificates.md)
- [長く動かしっぱなしの next dev がメモリを食い尽くす](docker/next-dev-memory-growth.md)
- [Node.js 25 以降のイメージで `corepack enable` が失敗する](docker/node25-corepack-not-bundled.md)
- [postgres イメージのメジャーバージョンを上げると、volume のデータが使われなくなる](docker/postgres-major-upgrade-pgdata.md)

## Node.js

- [node-build の定義が古くて、nodenv で Node.js を入れられないとき](node/nodenv-install-from-tarball.md)
- [手元の Node.js が `.node-version` より古いと、一部のテストだけが落ちる](node/run-tests-with-node-version-file.md)
- [Node.js の型ストリップで、拡張子なしで import し合う .ts を読む](node/register-hooks-extensionless-ts.md)
- [Vite は、モノレポのルートの PostCSS の設定も読む](node/vite-postcss-config-workspace-root.md)

## Go

- [Go で、cgo を使わずに写真のサムネイルを作る（JPEG・HEIC の速さとメモリ）](go/image-thumbnail-without-cgo.md)
- [Go で、cgo を使わずに HEIC を JPEG に変換する（色・向き・壊れたファイルへの備え）](go/heic-to-jpeg-without-cgo.md)

## pnpm

- [pnpm --filter で deploy スクリプトを動かすには run が必要](pnpm/filter-run-deploy.md)
- [モノレポで共通の依存のバージョンを pnpm の catalogs でまとめる](pnpm/catalogs-shared-deps.md)
- [pnpm exec の前の install が root 所有のファイルで失敗し、コマンドが見つからない](pnpm/verify-deps-before-run-permission-denied.md)
- [pnpm の minimumReleaseAge に、公開直後のパッケージだけ例外を作る](pnpm/minimum-release-age-exclude.md)

## Renovate

- [Renovate で Node.js の更新を止める](renovate/disable-node-updates.md)

## TypeScript

- [数千ファイルの移動と import の書き換えを、動作を変えずに行う](typescript/move-files-and-verify.md)
- [記録の時刻から「朝7時ごろと、夜7時ごろ」を求める](typescript/find-daily-times.md)
- [記録の間隔や回数から「いつもと違う」を伝えるときの、誤った知らせを減らす](typescript/detect-unusual-from-event-logs.md)
- [不定期に量った値から、「この1ヶ月で0.25kg減りました」のような増減を伝える](typescript/compare-irregular-measurements.md)
- [状態の変更の履歴から、「6日で解消しました」のような日数を伝える](typescript/durations-from-status-history.md)
- [「14回のうち13回できました」を、予定の回数と記録から求める](typescript/adherence-from-schedule-and-records.md)
- [「予約の日を過ぎました」「次の予約はあと21日です」を、記録だけから決める](typescript/appointment-reminders-from-records.md)
- [「1年前のきょうのメモがあります」を、記録から決める](typescript/on-this-day-from-records.md)
- [「30日続けて記録しています」「あと14日で誕生日です」を、日付から決める](typescript/streaks-and-milestones.md)
- [種類の違う記録を組み合わせて、「症状が出た日は、食事が少なめでした」を伝える](typescript/compare-across-record-types.md)

## GitHub

- [gh issue view --comments をパイプやスクリプトで使うと、本文が出ない](github/gh-view-comments-hides-body.md)
- [PR のレビューコメントに、スレッドの返信として答える](github/reply-to-review-comments.md)
- [Codex の PR 自動レビューが終わったかを gh で判定する](github/codex-review-status.md)
- [gh の statusCheckRollup には、取り消された古い CI も残る](github/status-check-rollup-cancelled.md)
- [PR の変更検知で、version だけを上げた package.json を除く](github/ignore-version-only-package-json.md)
- [PR の変更ファイルで、ジョブを実行するかを決めるときの落とし穴](github/pr-changed-files-job-filter.md)
- [コンフリクトしている PR では、pull_request の GitHub Actions が起動しない](github/conflicting-pr-skips-actions.md)
- [完成した大きな PR を積み上げ PR に分割する](github/split-pr-into-stack.md)
- [出してある PR の一部だけを、独立した別の PR に切り出す](github/extract-part-into-independent-pr.md)
- [積み上げ PR（スタック）をマージする](github/merge-stacked-prs.md)
- [大きな issue を、多くの子 issue（sub-issue）に分ける](github/create-many-sub-issues.md)

## Xcode

- [Xcode 27 の project.xcproj をコマンドで編集し、GitHub Actions でビルドする](xcode/project-xcproj.md)
- [Web の SVG アイコンを、色を差し替えられる形で SwiftUI に持ち込む](xcode/swiftui-svg-illustrations.md)
- [SwiftUI のアプリに Apollo iOS を入れて GraphQL を読み書きする](xcode/apollo-ios-graphql.md)
- [iOS アプリで、毎回変わるリフレッシュトークンを安全に扱う](xcode/ios-refresh-token-rotation.md)

## Web

- [フォームの多いページが、パスワードマネージャーの拡張機能で固まる](web/password-manager-form-scan.md)
- [iOS のホーム画面アプリで、ヘッダーがぼやける](web/ios-pwa-header-blur.md)
- [curl で取った画像が gzip のまま保存される](web/curl-gzip-content-encoding.md)
- [ホーム画面への追加（PWA のインストール）を勧めるバナーを出す](web/pwa-install-banner.md)
- [React Aria の Toast に、出るとき・消えるときのアニメーションを付ける](web/react-aria-toast-view-transitions.md)
- [React Aria で、押せる中身を持つヘルプの吹き出しを作る](web/react-aria-help-toggletip.md)
- [カレンダーアプリが購読する iCalendar のフィードを返す](web/icalendar-subscription-feed.md)
- [メールの「配信停止」を、ログインなしのワンクリックに対応させる（List-Unsubscribe）](web/list-unsubscribe-one-click.md)
- [ログイン後の戻り先の検証で、ドットセグメントから `//<ホスト>` が作られる](web/open-redirect-dot-segments.md)
- [利用者が切り替わったとき、QueryClient を替えるだけでは前の人のデータが残る](web/react-query-client-per-user.md)
- [家族やチームでデータを共有するサービスに、アカウントの削除を作る](web/account-deletion-with-shared-data.md)
- [管理者だけに絞っていた機能を、決めた日にすべてのユーザーへ公開する](web/publish-gated-feature.md)
- [Web アプリのログインを、スマホアプリからも使えるようにする](web/mobile-app-login-via-web-session.md)
- [Cookie のログインを、短命なトークンとリフレッシュトークンに分ける](web/refresh-token-rotation-in-cookies.md)
- [裏でサーバーに Cookie を付け直してもらうとき、待つあいだの変更を失わないようにする](web/cookie-reissue-race.md)
- [テーマなどの表示の設定を、Cookie と localStorage のどちらに置くか](web/browser-setting-cookie-or-localstorage.md)
- [iPhone の Safari で、写真の選択欄から HEIC が届くか JPEG が届くか](web/ios-safari-heic-file-input.md)
- [一覧の並べ替えを「上へ」「下へ」のボタンで作る](web/reorder-list-with-buttons.md)
- [フォームの中のカードを dnd-kit で並べ替える（React）](web/reorder-form-cards-with-dnd-kit.md)
- [応えるまで繰り返すリマインダーを、1 行の書き換えで送り直す](web/escalating-reminder-single-row.md)

## Playwright

- [Playwright を更新したあとにヘッドレスシェルが見つからないときの対処](playwright/install-headless-shell.md)
- [ハイドレーション前にスクリーンショットを撮ると、Next.js の「Issue」が出る](playwright/screenshot-before-hydration.md)
- [ページを開いた直後にボタンを押すと、ハイドレーション前でダイアログが開かない](playwright/press-before-hydration.md)
- [ページ全体のスクリーンショットに、遅延読み込みの画像を写す](playwright/lazy-images-full-page-screenshot.md)
- [Playwright で View Transition のアニメーションを確かめる](playwright/check-view-transition-animations.md)
- [View Transition の途中で撮ると、ページの中身がモーダルの上に重なって写る](playwright/wait-view-transition-before-screenshot.md)
- [Playwright でスクリーンショットの画素の値を読む](playwright/read-screenshot-pixels.md)
- [撮るたびに変わる値を、固定の値に置き換えてからスクリーンショットを撮る](playwright/replace-dynamic-values-before-screenshot.md)
- [ページ全体のスクリーンショットで、mask がスクロールした分だけずれる](playwright/full-page-mask-shifts-after-scroll.md)
- [リポジトリの Playwright の設定を変えずに、待ち時間だけ延ばして実行する](playwright/extend-config-timeout.md)
- [スクリーンショットで要素を囲んだ outline が、横スクロールの並びの中で切れる](playwright/highlight-outline-clipped.md)
- [Playwright で CSS アニメーションをコマごとに確かめる](playwright/check-css-animation-frames.md)
- [回線の制限（CDP）は、Service Worker を通る通信には効かない](playwright/network-throttling-service-worker.md)
- [まれに落ちる E2E・VRT の原因を探して直す](playwright/find-flaky-test-causes.md)

## Vitest

- [開閉状態を localStorage に保存する部品を Vitest でテストする](vitest/localstorage-persisted-disclosure-test.md)
- [`startTransition` の await のあとの表示が、送信中の表示より先に出てテストが落ちる](vitest/async-transition-pending-race.md)
- [大きな Uint8Array を toEqual で比べると、CI でときどきタイムアウトする](vitest/large-typed-array-to-equal-timeout.md)
- [Vitest で「Cannot use GraphQLObjectType from another module or realm」になる](vitest/graphql-another-module-or-realm.md)
- [テストデータの「先の日時」を固定すると、その日を過ぎてから落ちる](vitest/fixed-future-date-time-bomb.md)

## VRT

- [reg-suit の差分画像で、要素の高さが変わっただけかを見分ける](vrt/reg-suit-diff-layout-shift.md)
- [reg-suit の設定ファイルを、ルートではない場所に置く](vrt/reg-suit-config-path.md)
- [react-aria のダイアログの中で blur() すると、フォーカスが戻って VRT が揺れる](vrt/react-aria-modal-blur-refocus.md)
- [メールの HTML を Playwright の VRT で撮る](vrt/email-html-vrt.md)
- [「きょう」「きのう」のような相対的な日付の表示を VRT で撮る](vrt/relative-date-headings-seed.md)
- [VRT でブラウザの `new Date()` を固定し、日付のためのマスクをなくす](vrt/freeze-browser-clock.md)
- [サーバーが「きょう」から計算する表示を、応答を差し替えて VRT で撮る](vrt/server-computed-values-response-override.md)
- [テストのやり直しで残ったデータが、VRT の比較元の画像に写り込む](vrt/failed-test-leftover-in-baseline.md)
- [積み上げ PR の VRT が、比べる元の画像がないまま成功する](vrt/stacked-pr-missing-baseline.md)
- [reg-suit の比べる元を、画像のあるコミットから自分で選ぶ](vrt/reg-suit-baseline-with-snapshot.md)

## CSS

- [CSS だけで家系図のような図の接続線を描く](css/family-tree-connectors.md)
- [負のマージンではみ出させたボタンが隣との gap を打ち消す](css/negative-margin-hover-eats-gap.md)
- [操作の列をなくした表で、日本語の列が 1 文字ずつ折り返す](css/cjk-table-column-shrinks.md)
- [角丸の基礎値のトークンを大きくするときに確かめること](css/raise-base-radius-token.md)
- [スクロールバーの出し入れで横幅がずれるのを scrollbar-gutter で防ぐ](css/scrollbar-gutter-stable.md)
- [説明を並べた定義リストを、列に分けた表にする](css/definition-list-to-table.md)
- [fieldset の見出し（legend）をブラウザーのタブの形にする](css/fieldset-legend-browser-tab.md)
- [ol の li に display: flex を付けると、番号が出なくなる](css/ordered-list-flex-hides-marker.md)
- [見出しだけのモーダルで、見出しの下に余白が残る](css/modal-title-only-spacing.md)
- [選んだ定型の内容がフォームに入ったことを、動きで知らせる](css/highlight-autofilled-fields.md)
- [並びに足した要素を、高さを 0 から広げながら出す](css/expand-added-list-item.md)
- [見出しの文字とアイコンの縦の中央をそろえる](css/align-icon-with-japanese-text.md)
- [大きさを測らずに、CSS だけで小さなグラフの文字を置く](css/small-chart-labels-without-measuring.md)
- [文節で折り返す word-break: auto-phrase は、lang="ja" がないと効かない](css/auto-phrase-needs-lang.md)
- [重なる点の縁取りを、すべての点の下に敷く](css/overlapping-dots-outline-below.md)
- [折り返す並びの中で、長い名前だけがはみ出す](css/nowrap-label-overflows-flex-wrap.md)

## SVG

- [インライン SVG のアイコンの一部の色を、祖先の CSS 変数で差し替える](svg/recolor-icons-with-css-variables.md)
- [数色で描かれた PNG のイラストを、マスクに分けて CSS 変数の色で塗る](svg/recolor-raster-illustration-with-masks.md)
- [SVG のアイコンの候補を、大きさ・背景を変えて並べて比べる](svg/compare-icon-drafts-with-rsvg.md)
- [枠線の上に重ねた SVG の装飾を、枠線と段差なくつなげる](svg/decoration-joined-to-border.md)

## Mermaid

- [Mermaid の architecture-beta で崩れない構成図を書く](mermaid/architecture-beta-layout.md)

## MCP

- [MCP のツールで「だれがいつ作成・編集したか」を返す](mcp/record-change-history-in-tools.md)
- [MCP のツールの実装を、REST API と共用する](mcp/share-operations-with-rest-api.md)
- [OAuth の同意画面で、クライアント名のなりすましを見分けられるよう redirect_uri を見せる](mcp/oauth-consent-redirect-uri-display.md)

## クローラー

- [クロールした作品が、配信サイト側の ID の振り直しで重複登録される](crawler/duplicate-items-after-id-reissue.md)

## 規約・法務

- [個人で運営する無料の Web サービスの利用規約を書くときの注意点](legal/terms-of-service-japan.md)
- [個人で運営する無料の Web サービスのプライバシーポリシーを書くときの注意点](legal/privacy-policy-japan.md)

## RAID

- [Linux のソフトウェア RAID (md) を Mackerel で監視する](mdraid/README.md)
