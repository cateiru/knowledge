# CDK の assertions で、配列の一部の要素を部分一致で確かめる

2026年12月に、S3 バケットのライフサイクルルールを 1 件から 7 件に増やしたとき、AWS CDK（`aws-cdk-lib` 2.278.0）の `aws-cdk-lib/assertions` のテストで次のことがあった。

## 配列を素で書くと、要素の数まで一致させる必要がある

`hasResourceProperties` に渡したパターンでは、オブジェクトは部分一致（余分なキーがあってもよい）になるが、配列は要素の数まで一致させる。

```ts
template.hasResourceProperties('AWS::S3::Bucket', {
  LifecycleConfiguration: {
    Rules: [
      {
        Status: 'Enabled',
        ExpirationInDays: 180,
        TagFilters: [{ Key: 'auto-expire', Value: 'true' }],
      },
    ],
  },
});
```

ルールが 1 件のときはこれで通っていた。ルールを増やすと要素の数が合わなくなるので、先に `Match.arrayWith`（この要素を含む）に変えた（このまま落ちることは試していない）。

## `Match.arrayWith` の要素は完全一致になる

`Match.arrayWith` の要素に素のオブジェクトを渡すと、`hasResourceProperties` の中でも、余分なキーを許さない完全一致になった。

```ts
Rules: Match.arrayWith(
  prefixes.map((prefix) => ({
    Status: 'Enabled',
    ExpirationInDays: 180,
    Prefix: prefix,
    TagFilters: Match.absent(),
  })),
),
```

synth したルールには `Id` もあるため、次のエラーで落ちた。

```text
!!       Could not match arrayWith pattern 0. This is the closest match
        {
          "ExpirationInDays": 180,
!!         Unexpected key Id
          "Id": "ExpirePrefix-<prefix>",
          "Prefix": "<prefix>",
          "Status": "Enabled"
        },
```

要素を `Match.objectLike` で包むと部分一致になり、通った。

```ts
Rules: Match.arrayWith(
  prefixes.map((prefix) =>
    Match.objectLike({
      Status: 'Enabled',
      ExpirationInDays: 180,
      Prefix: prefix,
      // タグ条件と AND になっていないこと
      TagFilters: Match.absent(),
    }),
  ),
),
```

## 注意

- 素のオブジェクトのまま使いたいときは、全部のキー（`Id` を含む）を書けば完全一致で通る。タグ条件のルールのテストはそうした。
- `Match.arrayWith` は、パターンの要素が同じ順番で配列に含まれていることも求める（CDK のドキュメントより。順番を変えて試してはいない）。
