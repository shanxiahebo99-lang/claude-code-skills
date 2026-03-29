---
description: "朝のチェック。Gmail未読・今日のカレンダー・Notionタスク・Slackを確認して一日のサマリーを報告する。"
---

おはようございます！朝のチェックを行います。

## 手順

以下を**並列で**確認してください。

1. **Gmail受信トレイ**
   - Bash で以下を実行してIDリストを取得：
     ```
     gws gmail users messages list --params '{"userId": "me", "q": "in:inbox", "maxResults": 15}'
     ```
   - 取得したIDを**すべて並列**で以下のコマンドで詳細取得：
     ```
     gws gmail users messages get --params '{"userId": "me", "id": "<ID>", "format": "metadata", "metadataHeaders": ["Subject","From","Date"]}'
     ```
   - 対応が必要そうなものだけピックアップ（通知系・自動メール・セキュリティアラートは除外）

2. **今日・明日のGoogleカレンダー予定**
   - Bash で今日・明日の予定を並列取得。日付は実行時の今日・明日を使用：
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
   - 自分（`YOUR_SLACK_USER_ID`）へのメンションがあるメッセージを対象に、以下の判定を行う：
     - `reply_users` に自分のUser IDが**含まれている** → 自分がスレッドで返信済み → **要対応リストから除外**
     - `reply_users` に自分のUser IDが**含まれていない**（またはreply_count=0） → **要対応**として表示
   - ただし、自分が返信済みでも `latest_reply` が自分の返信より新しく（他者がその後に返信した可能性）、かつ返信内容が自分への問いかけを含む可能性がある場合は、`mcp__slack-mcp-server__slack_get_thread_replies` でスレッドを取得し確認する
   - ボット通知（bot_message）は基本スキップ。ただし自分へのメンションが含まれ未対応のものは拾う

## 報告フォーマット

```
## おはようございます！今日（M/D）のサマリーです

### 📅 今日の予定
- HH:MM 予定名

### ✅ 未対応タスク（優先度順）
- [高] タスク名（期限）
- [中] タスク名

### 📧 Gmail 要確認
- 件名（送信者）

### 💬 Slack 要対応
- 内容の要約

### 📌 明日以降の予定
- M/D HH:MM 予定名
```

## ルール
- 通知メール・セキュリティアラートは「Gmail要確認」に含めない
- タスクは優先度高→中→低の順に表示
- 予定・タスク・メールが何もない場合はその旨を一言で表示
- 簡潔に、余計な説明は省く
