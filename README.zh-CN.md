# SingChat MCP

[English](./README.md) | **简体中文** | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Français](./README.fr.md) | [Português](./README.pt.md) | [Español](./README.es.md) | [العربية](./README.ar.md) | [Русский](./README.ru.md) | [ไทย](./README.th.md) | [हिन्दी](./README.hi.md) | [اردو](./README.ur.md)

> 给你网站的免费在线客服 + AI 客服助手。在 **Claude Code、Cursor、ChatGPT、Grok、Gemini** 里一句话搭好。无需注册。

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-org.singchat%2Fsingchat-6E56CF)](https://registry.modelcontextprotocol.io/?search=org.singchat)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

**端点：** `https://mcp.singchat.org`

SingChat MCP 让任何支持 MCP 的 AI 助手都能创建一个免费的 SingChat 工作区、在你的网站放上在线客服挂件，然后管理会话、训练 AI、查看数据统计，全部在你的编辑器或聊天工具里完成。一条命令，零注册。

落地页：**https://mcp.singchat.org**

---

## 产品截图

[![SingChat 在线客服挂件嵌入网页应用的效果](./assets/singchat-live-chat-widget.png)](https://singchat.org)
*SingChat 在线客服挂件，一段 script 就嵌进真实产品。*

[![SingChat AI 客服助手在挂件里回答客户问题](./assets/singchat-ai-support-agent.png)](https://singchat.org)
*AI 客服助手即时回答客户问题，需要时无缝转人工。*

[![SingChat 挂件内置帮助中心的自助文章与 FAQ](./assets/singchat-help-center-articles.png)](https://singchat.org)
*内置帮助中心，把自助文章和 FAQ 直接放进挂件。*

[![SingChat 挂件内的知识库搜索](./assets/singchat-knowledge-base-search.png)](https://singchat.org)
*即时知识库搜索，访客自己就能找到答案。*

---

## 快速开始

### Claude Code

```bash
claude mcp add --transport http singchat https://mcp.singchat.org
```

然后直接对助手说：*「帮我的网站配好 SingChat。」* 它会执行 `singchat_setup`，自动开一个免费工作区,并在对话里**直接把可登录后台的账号密码交给你**（登录邮箱 + 临时密码 + 登录地址），外加一段可直接粘贴的嵌入代码和你的 API key。用这些信息在 https://singchat.org/login 登录就能进完整后台，之后在「设置」里改成自己的邮箱和密码。全程 AI 搞定，不用填注册表单。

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

在设置里开启 **开发者模式（Developer mode）**，然后把上面的地址加为远程 MCP connector。它也能作为 `search` / `fetch` connector 用于公司知识与 deep research。

### Grok（xAI）

进 `grok.com/connectors`，点 **New Connector**、**Custom**，粘贴上面的地址即可。Grok 会自动发现工具。

### Gemini（Gemini CLI）

把同一个地址加到 Gemini CLI 的 `settings.json` 里的 `mcpServers`：

```json
{
  "mcpServers": {
    "singchat": {
      "url": "https://mcp.singchat.org"
    }
  }
}
```

Gemini 手机/网页版目前还没有「添加 MCP」的按钮，所以走 Gemini CLI。

### 只支持 stdio 的客户端

```bash
npx mcp-remote https://mcp.singchat.org
```

> **不只是命令行。** MCP 就是一个 HTTPS 地址，凡是支持 MCP 的客户端都能用，包括 **Claude 桌面版（Mac/Windows）**、**ChatGPT 桌面版**、**claude.ai 网页版**、**ChatGPT 网页版**。地址都是同一个：`https://mcp.singchat.org`。

---

## 你可以做什么

接上之后，助手会拿到 17 个工具。每个工具只作用在与你 API key 绑定的工作区上，绝不接受任何租户参数。

| 工具 | 作用 |
| --- | --- |
| `singchat_setup` | 开一个免费工作区，返回后台登录账号密码、网站嵌入代码和 API key（无需注册） |
| `get_embed_snippet` | 获取工作区的 HTML / React / Next 嵌入代码 |
| `claim_account` | 获取认领链接，绑定从编辑器创建的工作区 |
| `list_conversations` / `get_conversation` | 浏览与读取访客会话 |
| `reply_to_conversation` / `resolve_conversation` | 实时回复、标记已解决，不用离开编辑器 |
| `add_knowledge` | 爬取网站或添加问答对来训练 AI（RAG） |
| `list_knowledge` / `search_knowledge` | 查看训练状态、检索知识库 |
| `configure_agent` / `set_keywords` | 调 AI 客服、模型、提示词、关键词自动回复 |
| `manage_faq` | 增删改查 FAQ |
| `get_analytics` | 会话、消息、解决率统计 |
| `search` / `fetch` | OpenAI 兼容工具，让同一地址可作为 ChatGPT connector |
| `ping` | 健康检查 |

---

## 为什么用 SingChat

- **免费起步、零注册**：`singchat_setup` 会即时开一个真实工作区。
- **AI 客服助手**：支持爬站 + 问答训练（RAG）、关键词规则、人工转接。
- **全平台接入**：原生 SDK 覆盖 Web、iOS、Android、React Native、Flutter；WebView 全屏客服可嵌进任意手机或桌面 App（一次接入，永久自动更新）；网页一段 script 即可加挂件；另有 Telegram / WhatsApp 渠道。
- **13 种语言**、白标品牌、托管平台，无需自建。

## 链接

- **落地页：** https://mcp.singchat.org
- **文档：** https://singchat.org/docs/mcp
- **MCP 目录：** [`org.singchat/singchat`](https://registry.modelcontextprotocol.io/?search=org.singchat)
- **官网：** https://singchat.org

## 许可

MIT，见 [LICENSE](./LICENSE)。本仓库存放托管版 SingChat MCP 服务器的公开清单、示例与文档。
