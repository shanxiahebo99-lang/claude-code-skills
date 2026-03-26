---
description: "本業終わりチェック。まなびーいんぐの作業セッションを開始する前にGmail・Slack・Notionタスクを確認して今夜やることを整理する。"
---

本業お疲れさまです！まなびーいんぐの作業を始めましょう。状況を確認します。

## 手順

以下を**並列で**確認してください。

1. **Gmail受信トレイ**
   - Bash で以下を実行してIDリストを取得：
     ```
     gws gmail users messages list --params '{"userId": "me", "q": "in:inbox", "maxResults": 15}'
     ```
   - 取得したIDを**すべて並列**で詳細取得：
     ```
     gws gmail users messages get --params '{"userId": "me", "id": "<ID>", "format": "metadata", "metadataHeaders": ["Subject","From","Date"]}'
     ```
   - まなびーいんぐ関係で対応が必要なものだけピックアップ（通知系・自動メールは除外）

2. **今日・明日のGoogleカレンダー予定**
   - Bash で今日・明日の予定を並列取得：
     ```
     TODAY=$(date +%Y-%m-%d); gws calendar events list --params "{\"calendarId\": \"primary\", \"timeMin\": \"${TODAY}T00:00:00+09:00\", \"timeMax\": \"${TODAY}T23:59:59+09:00\", \"singleEvents\": true, \"orderBy\": \"startTime\"}"
     ```
     ```
     TOMORROW=$(date -d tomorrow +%Y-%m-%d 2>/dev/null || date -v+1d +%Y-%m-%d); gws calendar events list --params "{\"calendarId\": \"primary\", \"timeMin\": \"${TOMORROW}T00:00:00+09:00\", \"timeMax\": \"${TOMORROW}T23:59:59+09:00\", \"singleEvents\": true, \"orderBy\": \"startTime\"}"
     ```

3. **Notionタスクリスト**
   - 以下のコマンドで未着手・進行中タスクを一括取得（期限昇順）：
     ```
     ntn api /v1/data_sources/YOUR_NOTION_DATASOURCE_ID/query -X POST 'filter:={"or":[{"property":"ステータス","status":{"equals":"未着手"}},{"property":"ステータス","status":{"equals":"進行中"}}]}' 'sorts:=[{"property":"期限","direction":"ascending"}]'
     ```
   - results[] からタスク名・ステータス・期限・優先度を読み取る
   - 期限切れは最優先、期限昇順・優先度順に表示

4. **Slack 確認**
   - `mcp__slack-mcp-server__slack_get_channel_history` でチャンネルID `YOUR_SLACK_CHANNEL_ID` の最新15件を確認
   - 自分（`YOUR_SLACK_USER_ID`）へのメンションや未対応の依頼があれば拾う

## 報告フォーマット

```
## 本業お疲れさまです！まなびーいんぐ作業開始（M/D）

### 🎯 今夜やること（優先順）
- [高] タスク名（期限）
- [中] タスク名

### 📅 今日・直近の予定
- HH:MM 予定名

### 📧 Gmail 要確認
- 件名（送信者）

### 💬 Slack 要対応
- 内容の要約

### 💡 Slackで新たに拾ったタスクがあればNotionに追加済み
```

## ルール
- Slackで新たに対応が必要なものが見つかれば、以下のコマンドでNotionタスクリストに自動追加する：
  ```
  ntn api /v1/pages -X POST 'parent:={"database_id":"YOUR_NOTION_DATABASE_ID"}' 'properties:={"タスク名":{"title":[{"text":{"content":"タスク名"}}]},"ステータス":{"status":{"name":"未着手"}},"優先度":{"select":{"name":"高"}},"ソース":{"select":{"name":"Slack"}}}'
  ```
- タスクは期限・優先度の順に表示（期限切れ間近を最優先）
- 何もなければ「対応事項なし・ゆっくりどうぞ」と表示
- 簡潔に、余計な説明は省く
