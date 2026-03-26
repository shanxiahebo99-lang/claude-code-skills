# Google CLI (gws) セットアップ手順

`/morning` `/eod` スキルで Gmail・Google Calendar を取得するために使います。

---

## 1. インストール

```bash
# pipx 経由（推奨）
pipx install gws-cli

# または pip
pip install gws-cli
```

> Node.js が必要な場合は https://nodejs.org/ja/ からインストールしてください。

---

## 2. 認証

```bash
gws auth login
```

ブラウザが開くので、まなびーいんぐの Google アカウントでログインします。

---

## 3. 動作確認

```bash
# 受信トレイのメッセージIDを取得
gws gmail users messages list --params '{"userId": "me", "q": "in:inbox", "maxResults": 3}'

# 今日のカレンダー予定を取得
TODAY=$(date +%Y-%m-%d)
gws calendar events list --params "{\"calendarId\": \"primary\", \"timeMin\": \"${TODAY}T00:00:00+09:00\", \"timeMax\": \"${TODAY}T23:59:59+09:00\", \"singleEvents\": true, \"orderBy\": \"startTime\"}"
```

レスポンスが返ってくれば設定完了です。

---

## トラブルシューティング

| 症状 | 対処 |
|---|---|
| `gws: command not found` | `pipx ensurepath` を実行してシェルを再起動 |
| 認証エラー | `gws auth login` を再実行 |
| API が有効になっていない | Google Cloud Console で Gmail API・Calendar API を有効化 |
