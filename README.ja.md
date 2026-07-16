[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | **日本語** | [한국어](./README.ko.md) | [Français](./README.fr.md) | [Português](./README.pt.md) | [Español](./README.es.md) | [العربية](./README.ar.md) | [Русский](./README.ru.md) | [ไทย](./README.th.md) | [हिन्दी](./README.hi.md) | [اردو](./README.ur.md)

# SingChat MCP

> あなたのウェブサイト向けの無料ライブチャット + AI サポートエージェント。**Claude Code、Cursor、ChatGPT、Grok、Gemini** から設定できます。サインアップ不要。

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-org.singchat%2Fsingchat-6E56CF)](https://registry.modelcontextprotocol.io/?search=org.singchat)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

**エンドポイント:** `https://mcp.singchat.org`

SingChat MCP を使うと、MCP に対応したあらゆる AI アシスタントが、無料の SingChat ワークスペースを作成し、ライブチャットのウィジェットをウェブサイトに設置し、さらに会話の管理、AI のトレーニング、分析データの閲覧まで、すべてエディターやチャットアプリから行えます。コマンド 1 つ、サインアップはゼロです。

ランディングページ: **https://mcp.singchat.org**

---

## スクリーンショット

[![SingChat live chat widget embedded in a web app dashboard](./assets/singchat-live-chat-widget.png)](https://singchat.org)
*SingChat のライブチャットウィジェット。スクリプトタグ 1 つで実際の製品に組み込まれています。*

[![SingChat AI support agent answering a customer question in the chat widget](./assets/singchat-ai-support-agent.png)](https://singchat.org)
*AI サポートエージェントが顧客の質問に即座に回答し、必要なときは有人対応に引き継ぎます。*

[![SingChat in-widget help center with self-service articles and FAQ](./assets/singchat-help-center-articles.png)](https://singchat.org)
*組み込みのヘルプセンターにより、セルフサービスの記事や FAQ をウィジェット内にそのまま表示できます。*

[![SingChat knowledge base search inside the chat widget](./assets/singchat-knowledge-base-search.png)](https://singchat.org)
*即時のナレッジベース検索により、訪問者は自分で答えを見つけられます。*

---

## クイックスタート

### Claude Code

```bash
claude mcp add --transport http singchat https://mcp.singchat.org
```

あとはアシスタントにこう頼むだけです。*「私のウェブサイト向けに SingChat をセットアップして。」* すると `singchat_setup` が実行され、無料のワークスペースが作成されて、チャット内で **すぐに使えるダッシュボードのログイン情報（メールアドレス + 一時パスワード + ログイン URL）**、貼り付けるだけの埋め込みスニペット、そして API キーが渡されます。その情報を使って https://singchat.org/login からログインすると完全なダッシュボードにアクセスでき、その後は設定画面でメールアドレスとパスワードを変更してください。この一連の流れはすべて AI が行い、サインアップフォームはありません。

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

接続すると、アシスタントは 17 個のツールを使えるようになります。すべてのツールは、あなたの API キーに紐づいたワークスペースに対してのみ動作し、テナントを指定する引数は一切受け付けません。

| ツール | 機能 |
| --- | --- |
| `singchat_setup` | 無料のワークスペースを作成し、ダッシュボードのログイン情報（メールアドレス + パスワード）、ウェブサイトの埋め込みスニペット、API キーを返します（サインアップ不要） |
| `get_embed_snippet` | あなたのワークスペース向けの HTML / React / Next 埋め込みコードを取得します |
| `claim_account` | エディターから作成したワークスペースを認証するためのリンクを取得します |
| `list_conversations` / `get_conversation` | 訪問者との会話を一覧表示して読みます |
| `reply_to_conversation` / `resolve_conversation` | エディターを離れずに、リアルタイムで返信しスレッドをクローズします |
| `add_knowledge` | ウェブサイトをクロールするか Q&A ペアを追加して AI をトレーニングします（RAG） |
| `list_knowledge` / `search_knowledge` | トレーニング状況を確認しナレッジを取得します |
| `configure_agent` / `set_keywords` | AI エージェント、モデル、プロンプト、キーワード自動返信を調整します |
| `manage_faq` | FAQ 項目の作成 / 更新 / 削除を行います |
| `get_analytics` | 会話、メッセージ、解決率の統計を取得します |
| `search` / `fetch` | OpenAI 互換のツールなので、同じ URL が ChatGPT コネクターとしても機能します |
| `ping` | ヘルスチェック |

---

## SingChat を選ぶ理由

- **無料プラン、サインアップ不要** で始められます。`singchat_setup` のフローが本物のワークスペースを即座にプロビジョニングします。
- **AI サポートエージェント** は、ウェブサイトのクロール + Q&A トレーニング（RAG）、キーワードルール、有人への引き継ぎに対応します。
- **あらゆるプラットフォームに埋め込み。** Web、iOS、Android、React Native、Flutter 向けのネイティブ SDK、SingChat をあらゆるモバイルアプリやデスクトップアプリに組み込めるフルスクリーンの WebView 埋め込み（一度つなげば自動更新されます）、あらゆるサイト向けのスクリプトタグ 1 つのウェブウィジェット、さらに Telegram / WhatsApp チャネルを備えています。
- **13 言語**、ホワイトラベルのブランディング、そしてホスティング型のプラットフォームで、自前でホストするものは何もありません。

## リンク

- **ランディング:** https://mcp.singchat.org
- **ドキュメント:** https://singchat.org/docs/mcp
- **MCP Registry:** [`org.singchat/singchat`](https://registry.modelcontextprotocol.io/?search=org.singchat)
- **ウェブサイト:** https://singchat.org

## ライセンス

MIT、[LICENSE](./LICENSE) を参照してください。このリポジトリには、ホスティング型の SingChat MCP サーバー向けの公開マニフェスト、サンプル、ドキュメントが含まれています。
