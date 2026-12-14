# next dev を起動すると、AGENTS.md に節が書き足される

## 症状

Next.js 16.5 のプロジェクトで `next dev` を起動したら、作業ツリーの `AGENTS.md` (`CLAUDE.md` からシンボリックリンクしていた) が変更済みになった (2026年12月に確認)。末尾に、次のような節が足されていた。

```markdown
<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. ...

<!-- END:nextjs-agent-upgrade -->
```

`next dev` のログにも、書き足したことが出ていた。

```text
✓ Generated upgrade instructions in AGENTS.md. Set `experimental.agentUpgrade: false` in next.config to disable.
```

## 原因

Next.js の `experimental.agentUpgrade` の機能。開発サーバーやビルドを起動すると、AI エージェント向けに、Next.js の更新の案内に従うよう求める節を `AGENTS.md` に書き込む。開発サーバーをコンテナの中で動かしていても、ソースのディレクトリをマウントしていれば、手元の `AGENTS.md` が書き換わる。

## 対処

- 意図せず書き換わっただけなら、ほかの変更と一緒にコミットしない。`git add` でファイルを指定してコミットすると混ざらない。
- 残すか消すかは、`AGENTS.md` を管理している人が決める。AI エージェントに作業させている場合は、勝手に戻させず、書き換わったことを報告させるとよい。
- 書き込ませたくないなら、ログに出ているとおり `next.config` で止める (ログの案内に従ったもので、止まることはまだ試していない)。

```ts
// next.config.ts
const nextConfig = {
  experimental: {
    agentUpgrade: false,
  },
};

export default nextConfig;
```

## 注意すること

- 節は `BEGIN`・`END` のコメントで囲まれているので、あとから消すときも範囲が分かる。
- `CLAUDE.md` を `AGENTS.md` へのシンボリックリンクにしていると、Claude Code が読む指示にもこの節が入る。
