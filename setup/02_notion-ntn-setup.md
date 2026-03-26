# Notion CLI (ntn) セットアップ手順

`/morning` `/eod` スキルで Notion タスクを取得・追加するために使います。

---

## 1. インストール

```bash
npm install -g ntn
```

---

## 2. 認証

```bash
ntn login
```

ブラウザが開くので Notion アカウントでログインします。

---

## 3. データソース ID・データベース ID の確認

スキルファイルで使う2つのIDが必要です。管理者（山元）からDMで受け取ってください。

| プレースホルダー | 内容 |
|---|---|
| `YOUR_NOTION_DATASOURCE_ID` | タスク検索用データソースID |
| `YOUR_NOTION_DATABASE_ID` | タスク追加先データベースID |

---

## 4. スキルファイルへの反映

`~/.claude/commands/morning.md` と `eod.md` を開き、プレースホルダーを置き換えます：

```
# 置換前
ntn api /v1/data_sources/YOUR_NOTION_DATASOURCE_ID/query

# 置換後（例）
ntn api /v1/data_sources/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/query
```

---

## 5. 動作確認

```bash
ntn api /v1/data_sources/YOUR_NOTION_DATASOURCE_ID/query -X POST \
  'filter:={"property":"ステータス","status":{"equals":"未着手"}}'
```

タスク一覧が返ってくれば設定完了です。

---

## トラブルシューティング

| 症状 | 対処 |
|---|---|
| `ntn: command not found` | Node.js が未インストール → https://nodejs.org/ja/ |
| 認証エラー | `ntn login` を再実行 |
| データソースが見つからない | IDが間違っていないか確認。管理者に再確認 |
