# Slack MCP セットアップ手順

`/morning` `/eod` スキルで Slack チャンネルを確認するために使います。
Claude Code の MCP（Model Context Protocol）機能を使って Slack と連携します。

---

## 事前準備

Slack Bot Token と Team ID を管理者（山元）から DM で受け取ってください。

| 項目 | 説明 |
|---|---|
| `SLACK_BOT_TOKEN` | `xoxb-` から始まるトークン |
| `SLACK_TEAM_ID` | `T` から始まるチームID |

---

## 1. Node.js の確認

```bash
npx --version
```

バージョンが表示されない場合は https://nodejs.org/ja/ からインストールしてください。

---

## 2. .env ファイルを作成

`.env.example` をコピーして `.env` を作成し、受け取ったトークンを記入します：

```bash
copy .env.example .env
```

`.env` を開いて記入：

```
SLACK_BOT_TOKEN=xoxb-ここにトークンを貼り付け
SLACK_TEAM_ID=Tここにチームidを貼り付け
```

---

## 3. .mcp.json を作成

`config/mcp.example.json` を作業フォルダにコピーして `.mcp.json` にリネームします：

```bash
copy config\mcp.example.json （作業フォルダ）\.mcp.json
```

`.mcp.json` を開いて `.env` に記入したトークンを貼り付けます：

```json
{
  "mcpServers": {
    "slack": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-slack"],
      "env": {
        "SLACK_BOT_TOKEN": "xoxb-ここに貼り付け",
        "SLACK_TEAM_ID": "Tここに貼り付け"
      }
    }
  }
}
```

---

## 4. Claude Code を再起動

設定を反映するために Claude Code を一度終了して再起動します。

---

## 5. 動作確認

Claude Code で以下と話しかけます：

```
まなびーいんぐのSlackチャンネル一覧を見せて
```

チャンネル一覧が返ってくれば設定完了です。

---

## 6. スキルファイルに自分の情報を設定

`~/.claude/commands/morning.md` と `eod.md` の以下のプレースホルダーを置き換えます：

| プレースホルダー | 内容 | 確認方法 |
|---|---|---|
| `YOUR_SLACK_CHANNEL_ID` | 確認したいチャンネルのID | Slack でチャンネル名右クリック → リンクをコピー → URL末尾の英数字 |
| `YOUR_SLACK_USER_ID` | 自分の Slack ユーザーID | プロフィール → ︙ → メンバーIDをコピー |

---

## トラブルシューティング

| 症状 | 対処 |
|---|---|
| 「slack というサーバーが見つからない」 | Claude Code を再起動していない → 再起動する |
| チャンネルが一部しか見えない | Bot がそのチャンネルに未参加 → `/invite @ボット名` を実行 |
| npx コマンドが遅い | 初回はパッケージをダウンロードするため時間がかかる（正常） |
