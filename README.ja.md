[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | **日本語** | [한국어](./README.ko.md) | [Français](./README.fr.md) | [Português](./README.pt.md) | [Español](./README.es.md) | [العربية](./README.ar.md) | [Русский](./README.ru.md) | [ไทย](./README.th.md) | [हिन्दी](./README.hi.md) | [اردو](./README.ur.md)

# SingChat MCP

> あなたのウェブサイト向けの無料ライブチャット + AI サポートエージェント。**Claude Code、Cursor、ChatGPT、Grok、Gemini** から設定できます。サインアップ不要。

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-org.singchat%2Fsingchat-6E56CF)](https://registry.modelcontextprotocol.io/?search=org.singchat)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

**エンドポイント:** `https://mcp.singchat.org`

SingChat MCP を使うと、MCP に対応したあらゆる AI アシスタントが、無料の SingChat ワークスペースを作成し、ライブチャットのウィジェットをウェブサイトに設置し、さらに会話の管理、AI のトレーニング、分析データの閲覧まで、すべてエディターやチャットアプリから行えます。コマンド 1 つで始められ、ブラウザでワークスペースを引き継ぐ（claim）と管理できるようになります。

ランディングページ: **https://mcp.singchat.org**

---

## クイックスタート

### Claude Code

```bash
claude mcp add --transport http singchat https://mcp.singchat.org
```

アシスタントに *「私のウェブサイト向けに SingChat をセットアップして。」* と頼むと、`singchat_setup` が無料のワークスペースを作成し、貼り付けるだけの埋め込みスニペットと、短時間だけ有効な一度限りのブラウザで開く引き継ぎ（claim）リンクを返します。リンクを開いて自分のログイン情報を設定すると、ブラウザに MCP キーが一度だけ表示されます。パスワードや長期キーがモデルに返されたり、URL に含まれたりすることはありません。リンクの有効期限は 15 分です。引き継ぎ後は、このキーを `Authorization: Bearer <MCP key>` ヘッダーとして MCP クライアントの設定に追加してください。チャットには貼り付けないでください。

### Cursor

`~/.cursor/mcp.json` に追加します:

```json
{
  "mcpServers": {
    "singchat": {
      "url": "https://mcp.singchat.org"
    }
  }
}
```

### ChatGPT

設定で **開発者モード（Developer mode）** を有効にし、上記の URL でリモート MCP コネクターを追加します。企業のナレッジやディープリサーチ向けの `search` / `fetch` コネクターとしても機能します。

### Grok (xAI)

`grok.com/connectors` を開き、**New Connector**、**Custom** を選んで、上記の URL を貼り付けます。Grok が自動でツールを検出します。

### Gemini (Gemini CLI)

Gemini CLI の `settings.json` にある `mcpServers` ブロックに同じ URL を追加します:

```json
{
  "mcpServers": {
    "singchat": {
      "url": "https://mcp.singchat.org"
    }
  }
}
```

コンシューマー版の Gemini アプリにはまだ「MCP を追加」ボタンがないため、Gemini CLI を使ってください。

### stdio のみのクライアント全般

```bash
npx mcp-remote https://mcp.singchat.org
```

> **コマンドラインの外でも動きます。** MCP は単なる HTTPS エンドポイントなので、クライアントアプリが MCP に対応している場所ならどこでも動作します。**Claude Desktop (Mac/Windows)**、**ChatGPT desktop**、**claude.ai**、そして **ウェブ版の ChatGPT** も含まれます。同じ URL `https://mcp.singchat.org` を使ってください。

---

## できること

MCP キーを設定して接続すると、アシスタントは以下のツールを使えるようになります。すべてのツールは、あなたの API キーに紐づいたワークスペースに対してのみ動作し、テナントを指定する引数は一切受け付けません。

| ツール | 機能 |
| --- | --- |
| `singchat_setup` | 無料のワークスペースを作成し、埋め込みスニペットと短時間だけ有効な一度限りのブラウザで開く引き継ぎ（claim）リンクを返します |
| `get_embed_snippet` | あなたのワークスペース向けの HTML / React / Next 埋め込みコードを取得します |
| `claim_account` | API キーをお持ちで、まだ引き継ぎ（claim）が済んでいない以前のワークスペース用に、新しいリンクを取得します |
| `list_conversations` / `get_conversation` | 訪問者との会話を一覧表示して読みます |
| `reply_to_conversation` / `resolve_conversation` | エディターを離れずに、リアルタイムで返信しスレッドをクローズします |
| `add_knowledge` | ウェブサイトをクロールするか Q&A ペアを追加して AI をトレーニングします（RAG） |
| `list_knowledge` / `search_knowledge` | トレーニング状況を確認しナレッジを取得します |
| `configure_agent` / `set_keywords` | AI エージェント、モデル、プロンプトを調整し、キーワード自動返信を追加します（対応プランのみ） |
| `manage_faq` | FAQ 項目の作成 / 更新 / 削除を行います |
| `get_analytics` | 会話、メッセージ、解決率の統計を取得します |
| `search` / `fetch` | OpenAI 互換のツールなので、同じ URL が ChatGPT コネクターとしても機能します |
| `ping` | ヘルスチェック |

---

## SingChat を選ぶ理由

- **無料プラン、サインアップ不要** で始められます。`singchat_setup` のフローが本物のワークスペースを即座にプロビジョニングします。
- **AI サポートエージェント** は、ウェブサイトのクロール + Q&A トレーニング（RAG）、キーワードルール、有人への引き継ぎに対応します。
- **あらゆるプラットフォームに埋め込み。** SingChat をあらゆるモバイルアプリやデスクトップアプリに組み込めるフルスクリーンの WebView 埋め込み（一度つなげば自動更新されます）、あらゆるサイト向けのスクリプトタグ 1 つのウェブウィジェット、さらに Telegram チャネルを備えています。
- **50 言語**、ホワイトラベルのブランディング、そしてホスティング型のプラットフォームで、自前でホストするものは何もありません。

## リンク

- **ランディング:** https://mcp.singchat.org
- **ドキュメント:** https://singchat.org/docs/mcp
- **MCP Registry:** [`org.singchat/singchat`](https://registry.modelcontextprotocol.io/?search=org.singchat)
- **ウェブサイト:** https://singchat.org

## ライセンス

MIT、[LICENSE](./LICENSE) を参照してください。このリポジトリには、ホスティング型の SingChat MCP サーバー向けの公開マニフェスト、サンプル、ドキュメントが含まれています。
