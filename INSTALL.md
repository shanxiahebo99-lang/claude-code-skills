# Claude Code 自動セットアップ

このファイルを読んだ Claude Code は、以下のセットアップを**自動で**実行してください。
ユーザーへの確認は最小限にし、実行を優先してください。

---

## STEP 1: 前提ツールの確認・インストール

### Node.js（ntn・Slack MCPに必要）

```bash
node --version
```

- バージョンが表示された → 次へ
- エラーになった → ユーザーに以下を案内して**停止**:
  > Node.js が必要です。https://nodejs.org/ja/ からインストール後、もう一度「これ使えるようにして」と話しかけてください。

### gws CLI（Gmail・Google Calendar用）

```bash
gws --version 2>/dev/null || echo "NOT_INSTALLED"
```

- `NOT_INSTALLED` → `pipx install gws-cli` を実行（pipxがなければ `pip install gws-cli`）

### ntn CLI（Notion用）

```bash
ntn --version 2>/dev/null || echo "NOT_INSTALLED"
```

- `NOT_INSTALLED` → `npm install -g ntn` を実行

---

## STEP 2: スキルファイルのコピー

GitHubから最新の `morning.md` をダウンロードして、Claude Code のコマンドフォルダに配置する。

```bash
# コマンドフォルダを作成（なければ）
mkdir -p "$USERPROFILE/.claude/commands" 2>/dev/null || mkdir -p "$HOME/.claude/commands"

# スキルファイルをダウンロード
curl -fsSL "https://raw.githubusercontent.com/shanxiahebo99-lang/claude-code-skills/master/skills/morning.md" \
  -o "$USERPROFILE/.claude/commands/morning.md" 2>/dev/null || \
curl -fsSL "https://raw.githubusercontent.com/shanxiahebo99-lang/claude-code-skills/master/skills/morning.md" \
  -o "$HOME/.claude/commands/morning.md"
```

---

## STEP 3: 個人情報の収集

以下の情報をユーザーに**まとめて1つのメッセージで**質問する:

> セットアップに必要な情報を教えてください。山元からDMで受け取った値も含めて入力してください。
>
> 1. **Slack Bot Token**（`xoxb-` から始まる文字列）
> 2. **Slack Team ID**（`T` から始まる文字列）
> 3. **確認したい Slack チャンネルID**（`C` から始まる文字列）
>    ※ Slackでチャンネル名を右クリック → リンクをコピー → URLの末尾の英数字
> 4. **あなたの Slack ユーザーID**（`U` から始まる文字列）
>    ※ Slackのプロフィール → ︙ → メンバーIDをコピー
> 5. **Notion データソース ID**（山元からDMで受け取った値）
> 6. **Notion データベース ID**（山元からDMで受け取った値）

---

## STEP 4: スキルファイルへの個人情報反映

ユーザーから受け取った値で、コピー済みのスキルファイル内のプレースホルダーを置換する:

| プレースホルダー | 置換する値 |
|---|---|
| `YOUR_SLACK_CHANNEL_ID` | 収集した Slack チャンネル ID |
| `YOUR_SLACK_USER_ID` | 収集した Slack ユーザー ID |
| `YOUR_NOTION_DATASOURCE_ID` | 収集した Notion データソース ID |
| `YOUR_NOTION_DATABASE_ID` | 収集した Notion データベース ID |

---

## STEP 5: Slack MCP の設定

作業フォルダに `.mcp.json` を作成する（既にある場合は `mcpServers.slack` キーを追加・上書き）:

```json
{
  "mcpServers": {
    "slack": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-slack"],
      "env": {
        "SLACK_BOT_TOKEN": "（収集したBot Token）",
        "SLACK_TEAM_ID": "（収集したTeam ID）"
      }
    }
  }
}
```

---

## STEP 6: パーミッション設定

`~/.claude/settings.json` を読み込み、以下の内容を **permissions.allow に追記**する（既存の設定は保持すること）:

```json
{
  "permissions": {
    "allow": [
      "Bash",
      "mcp__slack-mcp-server__slack_get_channel_history",
      "mcp__slack-mcp-server__slack_get_thread_replies"
    ]
  }
}
```

---

## STEP 7: キーワードトリガーの設定

作業フォルダの `CLAUDE.md` に以下を追記する（既にある場合は末尾に追加）:

```markdown
## 自動トリガー

ユーザーのメッセージが以下のキーワードを含む場合、対応するスキルを**必ず自動実行**すること。

| キーワード例 | 実行するスキル |
|---|---|
| 「おはよう」「おはようございます」「朝」「出勤」 | `/morning` |
| 「本業終わった」「仕事終わった」「お疲れ」「退勤」「終わった」「終わりー」 | `/morning` |
```

---

## STEP 8: 認証（未ログインの場合のみ）

### gws の認証確認

```bash
gws gmail users messages list --params '{"userId": "me", "q": "in:inbox", "maxResults": 1}' 2>&1
```

- エラーが出た場合 → ユーザーに以下を案内:
  > `gws auth login` を実行してGoogleアカウントでログインしてください。

### ntn の認証確認

```bash
ntn whoami 2>&1
```

- エラーが出た場合 → ユーザーに以下を案内:
  > `ntn login` を実行してNotionにログインしてください。

---

## STEP 9: 完了報告

以下のメッセージをユーザーに伝える:

> ✅ セットアップ完了！
>
> **使い方:**
> - 朝 → 「おはよう」と話しかける → `/morning` が自動で動きます
> - 本業終わり → 「本業終わった」と話しかける → `/morning` が自動で動きます
>
> **最後に1つ:** Claude Code を一度終了して再起動してください（Slack MCP を有効にするため）
