# agent-writing-rules

AIエージェントが読み手へ書く文章の負荷を下げるためのルール集です。特定のAIモデルや製品に依存しない形で配ります。

## 中身

| 置き場所 | 内容 | 役割 |
|---|---|---|
| `skills/cognitive-load-reporting/` | 報告のひな型、判断の提示、決めたことの記録 | スキルとして入れる本体 |
| `skills/japanese-writing-knowhow/` | 日本語の文章ノウハウ（公開資料5件の統合） | スキルとして入れる本体 |
| `AGENTS.pointer.md` | 「文章を書くときは、このスキルを使う」と指示する短い文章 | 使う側の `AGENTS.md` に貼る |
| `AGENTS.snippet.md` | 前提のルールと、出す前の確認5項目を短くまとめた文章 | スキルが使えない環境向けの予備 |
| `docs/guide.md` | 施策の説明・効果と根拠・期待する結果、優先順位、注意事項、出典 | 人間が読むガイド（エージェント向けではない） |

## 使い方

基本の形は、スキルを入れて、`AGENTS.md` には参照の指示だけを書くことです。本文をコピーして貼る形にはしません。本文を貼ると、置いた場所ごとに古い写しが残り、更新が行き渡らなくなるためです。

### 1. スキルを入れる

スキルに対応したエージェントでは、次のコマンドで入れます。

```
npx skills add rectaris/agent-writing-rules
```

手で入れる場合は、`skills/` の下のフォルダを、使うエージェントのスキル置き場にコピーします（Codex はリポジトリの `.agents/skills/`、など）。

更新するときは、スキルを新しい版に入れ替えます（例: `npx skills update`）。使う側のファイルは変更しません。

### 2. AGENTS.md に参照の指示を書く

`AGENTS.pointer.md` の中身を、使うリポジトリの `AGENTS.md` に貼ります。数行だけです。

- Codex、OpenCode、Cursor などは、リポジトリの `AGENTS.md` を自動で読みます。その指示に従い、文章を書くときにスキルが使われます。
- スキルの仕組み自体にも、説明文に合う作業でスキルを選ぶ働きがあります。参照の指示は、その確実さを上げるためのものです。

### 3. 参照を、そのまま読み込みに変えられる環境

製品によっては、参照先のファイルを自動で読み込む指定ができます。その場合は、参照の指示より確実です。

- Claude Code: `CLAUDE.md` に `@AGENTS.md` と書くと、`AGENTS.md` の中身が取り込まれます。
- OpenCode: 設定ファイル `opencode.json` の `instructions` に、ファイルの場所や URL を書くと、その内容が読み込まれます。このリポジトリの URL を直接書くこともできます。

### 4. スキルが使えない環境（予備）

スキルも取り込みの指定も使えない環境では、`AGENTS.snippet.md` の全文を `AGENTS.md` に貼ります。マーカーのコメント行（`<!-- agent-writing-rules:AGENTS.snippet.md -->` から `<!-- /agent-writing-rules:AGENTS.snippet.md -->` まで）ごと貼ると、更新するときに差し替える範囲が分かります。この形は、更新のたびに貼り直しが必要です。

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
