# agent-writing-rules

AIエージェントが読み手へ書く文章の負荷を下げるための決まり集です。特定のAIモデルや製品に依存しない形で配ります。

## 中身

| 置き場所 | 内容 | 読み込まれ方 |
|---|---|---|
| `AGENTS.snippet.md` | 前提の決まりと、出す前の確認5項目を短くまとめた文章 | `AGENTS.md` に取り込むと、エージェントが常時読みます |
| `skills/cognitive-load-reporting/` | 報告のひな型、判断の提示、決めたことの記録 | スキルとして入れると、必要なときに読みます |
| `skills/japanese-writing-knowhow/` | 日本語の文章ノウハウ（公開資料5件の統合） | スキルとして入れると、必要なときに読みます |

## 使い方

### 1. AGENTS.md に取り込む（常時適用）

`AGENTS.snippet.md` の全文を、使うリポジトリの `AGENTS.md` に貼ります。マーカーのコメント行（`<!-- agent-writing-rules:AGENTS.snippet.md -->` から `<!-- /agent-writing-rules:AGENTS.snippet.md -->` まで）ごと貼ると、更新するときに差し替える範囲が分かります。

- Codex、OpenCode、Cursor などは、リポジトリの `AGENTS.md` を自動で読みます。
- Claude Code は `CLAUDE.md` を読みます。`CLAUDE.md` に `@AGENTS.md` と書くと、同じ内容を取り込めます。

更新したときは、貼った範囲を新しい `AGENTS.snippet.md` で差し替えます。スキルの更新だけでは、貼った文章は新しくなりません。

### 2. スキルとして入れる（必要なときに適用）

スキルに対応したエージェントでは、次のコマンドで入れます。

```
npx skills add rectaris/agent-writing-rules
```

手で入れる場合は、`skills/` の下のフォルダを、使うエージェントのスキル置き場にコピーします（Codex はリポジトリの `.agents/skills/`、など）。

## 出典

日本語の文章ノウハウは、次の公開資料を統合したものです。各資料のライセンスは各リポジトリを確認してください。

- kulikala/wakariyasu — https://github.com/kulikala/wakariyasu
- coji/natural-japanese — https://github.com/coji/natural-japanese
- k16shikano の文章規範（Gist） — https://gist.github.com/k16shikano/fd287c3133457c4fd8f5601d34aa817d
- hikimay/japanese-tech-writing — https://github.com/hikimay/japanese-tech-writing
- nanaism/yomiyasu — https://github.com/nanaism/yomiyasu

このリポジトリの日本語ノウハウ部分は、上記の資料の更新に合わせて見直します。

## ライセンス

MIT License。詳しくは `LICENSE` を見てください。統合したノウハウの出典資料については、各資料のライセンスが適用されます。
