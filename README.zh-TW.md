[English](./README.md) | [简体中文](./README.zh-CN.md) | **繁體中文** | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Français](./README.fr.md) | [Português](./README.pt.md) | [Español](./README.es.md) | [العربية](./README.ar.md) | [Русский](./README.ru.md) | [ไทย](./README.th.md) | [हिन्दी](./README.hi.md) | [اردو](./README.ur.md)

# SingChat MCP

> 給你網站的免費線上客服 + AI 客服助手。在 **Claude Code、Cursor、ChatGPT、Grok、Gemini** 裡一句話就能搭好。無需註冊。

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-org.singchat%2Fsingchat-6E56CF)](https://registry.modelcontextprotocol.io/?search=org.singchat)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

**端點：** `https://mcp.singchat.org`

SingChat MCP 讓任何支援 MCP 的 AI 助手都能建立一個免費的 SingChat 工作區、在你的網站放上線上客服掛件，然後管理會話、訓練 AI、查看數據統計，全部在你的編輯器或聊天工具裡完成。一條指令就能開始，在瀏覽器認領後即可管理。

落地頁：**https://mcp.singchat.org**

---

## 快速開始

### Claude Code

```bash
claude mcp add --transport http singchat https://mcp.singchat.org
```

然後直接對助手說：*「幫我的網站配好 SingChat。」* `singchat_setup` 會建立免費工作區，回傳可直接貼上的嵌入程式碼和一條短期、單次使用的瀏覽器認領連結。開啟連結設定自己的登入資訊；認領完成後，瀏覽器只顯示一次 MCP Key。密碼和長期金鑰不會回傳給模型，也不會寫入網址。連結 15 分鐘內有效。認領後，把這把 Key 以 `Authorization: Bearer <MCP key>` 標頭加到 MCP 客戶端設定裡，不要貼進聊天。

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

帶上 MCP Key 連上之後，助手可以使用下面這些工具。每個工具只作用在與你 API key 綁定的工作區上，絕不接受任何租戶參數。

| 工具 | 作用 |
| --- | --- |
| `singchat_setup` | 建立免費工作區，回傳網站嵌入程式碼和一條短期、單次使用的瀏覽器認領連結 |
| `get_embed_snippet` | 取得工作區的 HTML / React / Next 嵌入程式碼 |
| `claim_account` | 為已有 API key、但還沒認領的舊工作區取得新的認領連結 |
| `list_conversations` / `get_conversation` | 瀏覽與讀取訪客會話 |
| `reply_to_conversation` / `resolve_conversation` | 即時回覆、標記已解決，不用離開編輯器 |
| `add_knowledge` | 爬取網站或新增問答對來訓練 AI（RAG） |
| `list_knowledge` / `search_knowledge` | 查看訓練狀態、檢索知識庫 |
| `configure_agent` / `set_keywords` | 調整 AI 客服、模型、提示詞；新增關鍵字自動回覆（限包含此功能的方案） |
| `manage_faq` | 新增／更新／刪除 FAQ 項目 |
| `get_analytics` | 會話、訊息、解決率統計 |
| `search` / `fetch` | OpenAI 相容工具，讓同一個網址可作為 ChatGPT connector |
| `ping` | 健康檢查 |

---

## 為什麼選 SingChat

- **免費方案、零註冊**即可開始。`singchat_setup` 流程會即時開通一個真實工作區。
- **AI 客服助手**：支援網站爬取 + 問答訓練（RAG）、關鍵字規則、人工轉接。
- **全平台嵌入。** WebView 全螢幕客服可嵌進任意手機或桌面 App（一次接入，自動更新）；網頁一段 script 標籤即可加掛件；另有 Telegram 管道。
- **50 種語言**、白標品牌、託管平台，無需自建。

## 連結

- **落地頁：** https://mcp.singchat.org
- **文件：** https://singchat.org/docs/mcp
- **MCP 目錄：** [`org.singchat/singchat`](https://registry.modelcontextprotocol.io/?search=org.singchat)
- **官網：** https://singchat.org

## 授權

MIT，見 [LICENSE](./LICENSE)。本儲存庫存放託管版 SingChat MCP 伺服器的公開清單、範例與文件。
