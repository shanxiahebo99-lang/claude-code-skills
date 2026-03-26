# claude-code-skills

まなびーいんぐチーム向け Claude Code スキル集。

朝・夕のチェックルーティンを自動化します。

## 含まれるスキル

| スキル | 呼び出し方 | 内容 |
|---|---|---|
| `/morning` | 「おはよう」と話しかける | Gmail・カレンダー・Notion・Slack を一括確認 |
| `/eod` | 「本業終わった」などと話しかける | まなびーいんぐ作業開始前の状況確認 |

## 必要なツール

| ツール | 用途 | セットアップ |
|---|---|---|
| `gws` CLI | Gmail・Googleカレンダー取得 | [セットアップ手順](setup/01_google-cli-setup.md) |
| `ntn` CLI | Notionタスク取得・追加 | [セットアップ手順](setup/02_notion-ntn-setup.md) |
| Slack MCP | Slackチャンネル確認 | [セットアップ手順](setup/03_slack-mcp-setup.md) |

## クイックスタート

### 1. スキルファイルをコピー

```bash
# Windowsの場合（Claude Codeのコマンドフォルダへコピー）
copy skills\morning.md %USERPROFILE%\.claude\commands\morning.md
copy skills\eod.md     %USERPROFILE%\.claude\commands\eod.md
```

### 2. スキルファイル内のプレースホルダーを書き換える

`skills/morning.md` と `skills/eod.md` を開き、以下を自分の値に置換する：

| プレースホルダー | 内容 | 確認方法 |
|---|---|---|
| `YOUR_SLACK_CHANNEL_ID` | 確認したいSlackチャンネルのID | チャンネル名右クリック → リンクをコピー → 末尾の英数字 |
| `YOUR_SLACK_USER_ID` | 自分のSlack User ID | Slackプロフィール → ︙ → メンバーIDをコピー |
| `YOUR_NOTION_DATASOURCE_ID` | NotionタスクDBのデータソースID | 設定方法教えます（今後チーム運用の可能性があります） |
| `YOUR_NOTION_DATABASE_ID` | NotionタスクDBのデータベースID | 設定方法教えます（今後チーム運用の可能性があります） |

### 3. 各ツールをセットアップ

上記「必要なツール」の各セットアップ手順を実施。

### 4. CLAUDE.md に自動トリガーを設定（任意）

```bash
copy config\CLAUDE.example.md （作業フォルダ）\CLAUDE.md
```

「おはよう」と話しかけると `/morning` が自動実行されるようになります。

---

## Slack トークンについて

Slack Bot Token・Team ID は管理者（山元）からDMで受け取ってください。
`.env.example` を参考に `.env` を作成し、トークンを記入します（`.env` はGitにコミットしないこと）。
