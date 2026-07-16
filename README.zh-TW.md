[English](./README.md) | [简体中文](./README.zh-CN.md) | **繁體中文** | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Français](./README.fr.md) | [Português](./README.pt.md) | [Español](./README.es.md) | [العربية](./README.ar.md) | [Русский](./README.ru.md) | [ไทย](./README.th.md) | [हिन्दी](./README.hi.md) | [اردو](./README.ur.md)

# SingChat MCP

> 給你網站的免費線上客服 + AI 客服助手。在 **Claude Code、Cursor、ChatGPT、Grok、Gemini** 裡一句話就能搭好。無需註冊。

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-org.singchat%2Fsingchat-6E56CF)](https://registry.modelcontextprotocol.io/?search=org.singchat)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

**端點：** `https://mcp.singchat.org`

SingChat MCP 讓任何支援 MCP 的 AI 助手都能建立一個免費的 SingChat 工作區、在你的網站放上線上客服掛件，然後管理會話、訓練 AI、查看數據統計，全部在你的編輯器或聊天工具裡完成。一條指令，零註冊。

落地頁：**https://mcp.singchat.org**

---

## 產品截圖

[![SingChat live chat widget embedded in a web app dashboard](./assets/singchat-live-chat-widget.png)](https://singchat.org)
*SingChat 線上客服掛件，只需一段 script 標籤即可嵌入真實產品。*

[![SingChat AI support agent answering a customer question in the chat widget](./assets/singchat-ai-support-agent.png)](https://singchat.org)
*AI 客服助手即時回答顧客問題，並在需要時轉接真人。*

[![SingChat in-widget help center with self-service articles and FAQ](./assets/singchat-help-center-articles.png)](https://singchat.org)
*內建說明中心，把自助文章與常見問答直接放進掛件裡。*

[![SingChat knowledge base search inside the chat widget](./assets/singchat-knowledge-base-search.png)](https://singchat.org)
*即時知識庫搜尋，讓訪客自己就能找到答案。*

---

## 快速開始

### Claude Code

```bash
claude mcp add --transport http singchat https://mcp.singchat.org
```

然後直接對助手說：*「幫我的網站配好 SingChat。」* 它會執行 `singchat_setup`，自動開一個免費工作區，並在對話裡**直接把可登入後台的帳號密碼交給你**（登入信箱 + 臨時密碼 + 登入網址），外加一段可直接貼上的嵌入程式碼和你的 API key。用這些資訊在 https://singchat.org/login 登入就能進入完整後台，之後在「設定」裡改成自己的信箱和密碼。全程由 AI 搞定，不用填註冊表單。

### Cursor

加到 `~/.cursor/mcp.json`：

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

在設定裡開啟 **開發者模式（Developer mode）**，然後把上面的網址加為遠端 MCP connector。它也能作為 `search` / `fetch` connector，用於公司知識與 deep research。

### Grok（xAI）

進 `grok.com/connectors`，點 **New Connector**、**Custom**，貼上上面的網址即可。Grok 會自動發現工具。

### Gemini（Gemini CLI）

把同一個網址加到 Gemini CLI 的 `settings.json` 裡的 `mcpServers` 區塊：

```json
{
  "mcpServers": {
    "singchat": {
      "url": "https://mcp.singchat.org"
    }
  }
}
```

消費版 Gemini App 目前還沒有「新增 MCP」的按鈕，所以請走 Gemini CLI。

### 只支援 stdio 的客戶端

```bash
npx mcp-remote https://mcp.singchat.org
```

> **不只是命令列。** MCP 就是一個 HTTPS 端點，因此凡是客戶端 App 支援 MCP 的地方都能用，包括 **Claude Desktop（Mac/Windows）**、**ChatGPT 桌面版**、**claude.ai**、**ChatGPT 網頁版**。網址都用同一個：`https://mcp.singchat.org`。

---

## 你可以做什麼

連上之後，助手會拿到 17 個工具。每個工具只作用在與你 API key 綁定的工作區上，絕不接受任何租戶參數。

| 工具 | 作用 |
| --- | --- |
| `singchat_setup` | 建立一個免費工作區，返回後台登入帳號密碼、網站嵌入程式碼和 API key（無需註冊） |
| `get_embed_snippet` | 取得工作區的 HTML / React / Next 嵌入程式碼 |
| `claim_account` | 取得認領連結，綁定從編輯器建立的工作區 |
| `list_conversations` / `get_conversation` | 瀏覽與讀取訪客會話 |
| `reply_to_conversation` / `resolve_conversation` | 即時回覆、標記已解決，不用離開編輯器 |
| `add_knowledge` | 爬取網站或新增問答對來訓練 AI（RAG） |
| `list_knowledge` / `search_knowledge` | 查看訓練狀態、檢索知識庫 |
| `configure_agent` / `set_keywords` | 調整 AI 客服、模型、提示詞、關鍵字自動回覆 |
| `manage_faq` | 新增／更新／刪除 FAQ 項目 |
| `get_analytics` | 會話、訊息、解決率統計 |
| `search` / `fetch` | OpenAI 相容工具，讓同一個網址可作為 ChatGPT connector |
| `ping` | 健康檢查 |

---

## 為什麼選 SingChat

- **免費方案、零註冊**即可開始。`singchat_setup` 流程會即時開通一個真實工作區。
- **AI 客服助手**：支援網站爬取 + 問答訓練（RAG）、關鍵字規則、人工轉接。
- **全平台嵌入。** 原生 SDK 覆蓋 Web、iOS、Android、React Native、Flutter；WebView 全螢幕客服可嵌進任意手機或桌面 App（一次接入，永久自動更新）；網頁一段 script 標籤即可加掛件；另有 Telegram / WhatsApp 管道。
- **13 種語言**、白標品牌、託管平台，無需自建。

## 連結

- **落地頁：** https://mcp.singchat.org
- **文件：** https://singchat.org/docs/mcp
- **MCP 目錄：** [`org.singchat/singchat`](https://registry.modelcontextprotocol.io/?search=org.singchat)
- **官網：** https://singchat.org

## 授權

MIT，見 [LICENSE](./LICENSE)。本儲存庫存放託管版 SingChat MCP 伺服器的公開清單、範例與文件。
