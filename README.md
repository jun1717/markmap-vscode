# Markmap Workspace

Markdownを書くだけで、MarkmapのマインドマップHTMLを生成するための作業フォルダです。

## 使い方

1. `maps/getting-started.md` を編集する
2. HTMLを生成する

```bash
npm run build
```

3. 生成された `dist/getting-started.html` をブラウザで開く

編集中に自動生成したい場合は、以下を実行します。

```bash
npm run preview
```

VS Codeで使う場合は、拡張機能 `Markmap` を入れるとMarkdownを直接プレビューできます。

## Markdownの基本

- `#` や `##` の見出しが大きな枝になります
- 箇条書きはその見出し配下の枝になります
- コード、リンク、強調など通常のMarkdownも一部使えます
