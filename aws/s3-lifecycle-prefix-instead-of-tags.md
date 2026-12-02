# S3 のライフサイクルで消す置き場は、タグではなくプレフィックスで指定する

2026年12月に、複数のリポジトリの CI がコミットごとに VRT レポート（reg-suit）や Storybook を置いている S3 バケットで、180日後に自動削除する条件をオブジェクトタグからプレフィックスに切り替えた（AWS CDK で管理）。

## タグ運用の費用

それまでは `auto-expire=true` タグの付いたオブジェクトを消すライフサイクルルールにして、CI がアップロード後に全オブジェクトへ `aws s3api put-object-tagging` でタグを付けていた。reg-suit の S3 プラグイン（reg-publish-s3-plugin）がアップロード時のタグ付けに対応していないためだった。

この運用では次の費用がかかる。

- タグ付けのリクエスト（Cost Explorer の使用タイプでは `WriteObjectTagging`）。オブジェクト 1 件ごとに 1 回なので、アップロード（`PutObject`）と同じ件数になる。
- 付けたタグの保管料（`ObjectTagCount`）。
- タグを付ける対象を集める `list-objects-v2`。

2026年11月の請求では、`WriteObjectTagging` が `PutObject` とほぼ同額で、`ObjectTagCount` と合わせて S3 の費用の約45%を占めていた。

## プレフィックスで指定する

置き場がコミットごとに `<project>/vrt/<コミット SHA>/...` のように分かれていて、配下をすべて消してよいなら、プレフィックス条件のルールにすればタグ付けがいらなくなる。

```ts
const AUTO_EXPIRE_PREFIXES = [
  '<project>/vrt/',
  '<project>/vrt-admin/',
  '<project>/storybook/',
];

new s3.Bucket(this, 'Bucket', {
  lifecycleRules: [
    ...AUTO_EXPIRE_PREFIXES.map(
      (prefix): s3.LifecycleRule => ({
        id: `ExpirePrefix-${prefix}`,
        enabled: true,
        prefix,
        expiration: cdk.Duration.days(180),
      }),
    ),
  ],
});
```

`cdk synth` すると、ルールごとに `Prefix` と `ExpirationInDays` が出る。デプロイ後に、バケットに反映されたルールを読み取って確かめた。

```sh
aws s3api get-bucket-lifecycle-configuration --bucket <bucket> --output json
```

- テンプレートではルール直下の `Prefix` だったものが、S3 からは `Filter.Prefix` として返ってきた。タグ条件のルールは `Filter.And` に `"Prefix": ""` と `Tags` が入った形で返ってきた。
- 2026年12月時点では、オブジェクトが実際に消えることはまだ確かめていない。

## 利用側のタグ付けのステップを消す

バケット側のルールを反映したあと、利用側の CI（GitHub Actions）から次のものを消した。

- reg-suit の実行・`aws s3 sync` のあとにある、`list-objects-v2` と `put-object-tagging` でタグを付けるステップ。
- タグ付けのステップでだけ使っていた環境変数（バケット名など）。reg-suit はバケット名を `regconfig.json` から読むので、VRT のジョブではいらなくなった。`aws s3 sync` の宛先に使っているジョブでは残す。

OIDC で AssumeRole するための `id-token: write` と認証のステップは、アップロードに要るので残す。`aws-actions/configure-aws-credentials` の `role-skip-session-tagging` は STS のセッションタグの設定で、オブジェクトのタグとは関係ない。

置き場のプレフィックスを変えるとルールの対象から外れてしまうので、ワークフローのプレフィックスの定義に「変えるときはバケット側のルールも合わせる」とコメントを残した。

消したあとの PR の CI で、アップロードされたオブジェクトにタグが付いていないことを確かめた。

```sh
aws s3api get-object-tagging --bucket <bucket> --key <prefix>/<コミット SHA>/index.html --output json
```

`"TagSet": []` が返れば、タグなしで置かれている（プレフィックスのルールで消える）。

## 注意

- プレフィックスは単純な文字列の前方一致。`<project>/vrt` と書くと `<project>/vrt-admin/` にもマッチするので、末尾に `/` を付けて置き場を区切る。付ける前に、利用側の設定（reg-suit の `pathPrefix` や `aws s3 sync` の宛先）から、実際のキーが `<プレフィックス>/<コミット SHA>/...` になっていることを確かめた。
- プレフィックスのルールは、ルールを追加する前からある配下のオブジェクトにも、作成日から数えて効く（S3 の仕様）。タグの有無に関係なく消えるので、残したいものが混ざっていないか確かめる。
- タグ運用で置いたオブジェクトが残っているあいだは、タグ条件のルールも残しておく。移行の順番は、バケット側にプレフィックスのルールをデプロイしてから、利用側のタグ付けのステップを消す。
- S3 のライフサイクルルールは「特定のタグが無いオブジェクト」を条件にできない。消したくないものを除外したいときは、消すものの置き場をプレフィックスで分ける。
- CDK の `cdk deploy` を CI で動かしていない構成では、マージしてもルールは反映されない。手動でデプロイする。
