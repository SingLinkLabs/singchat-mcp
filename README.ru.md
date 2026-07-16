[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Français](./README.fr.md) | [Português](./README.pt.md) | [Español](./README.es.md) | [العربية](./README.ar.md) | **Русский** | [ไทย](./README.th.md) | [हिन्दी](./README.hi.md) | [اردو](./README.ur.md)

# SingChat MCP

> Бесплатный живой чат и AI-агент поддержки для вашего сайта. Настройте его из **Claude Code, Cursor, ChatGPT, Grok или Gemini**. Без регистрации.

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-org.singchat%2Fsingchat-6E56CF)](https://registry.modelcontextprotocol.io/?search=org.singchat)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

**Конечная точка:** `https://mcp.singchat.org`

SingChat MCP позволяет любому AI-ассистенту с поддержкой MCP создать бесплатное рабочее пространство SingChat, разместить виджет живого чата на вашем сайте, а затем управлять диалогами, обучать AI и просматривать аналитику, всё это прямо из вашего редактора или чат-приложения. Одна команда, ноль регистраций.

Лендинг: **https://mcp.singchat.org**

---

## Скриншоты

[![SingChat live chat widget embedded in a web app dashboard](./assets/singchat-live-chat-widget.png)](https://singchat.org)
*Виджет живого чата SingChat, встроенный в реальный продукт с помощью одного тега скрипта.*

[![SingChat AI support agent answering a customer question in the chat widget](./assets/singchat-ai-support-agent.png)](https://singchat.org)
*AI-агент поддержки мгновенно отвечает на вопросы клиентов и передаёт диалог оператору, когда это нужно.*

[![SingChat in-widget help center with self-service articles and FAQ](./assets/singchat-help-center-articles.png)](https://singchat.org)
*Встроенный центр помощи размещает статьи самообслуживания и FAQ прямо внутри виджета.*

[![SingChat knowledge base search inside the chat widget](./assets/singchat-knowledge-base-search.png)](https://singchat.org)
*Мгновенный поиск по базе знаний позволяет посетителям находить ответы самостоятельно.*

---

## Быстрый старт

### Claude Code

```bash
claude mcp add --transport http singchat https://mcp.singchat.org
```

Затем просто попросите вашего ассистента: *«Настрой SingChat для моего сайта.»* Он запускает `singchat_setup`, который создаёт бесплатное рабочее пространство и выдаёт вам прямо в чате **готовые данные для входа в панель управления (email + временный пароль + URL для входа)**, готовый к вставке фрагмент для встраивания и ваш API-ключ. Войдите на https://singchat.org/login с этими данными, чтобы попасть в полную панель управления, затем измените email и пароль в разделе «Настройки». Всё это делает AI, без формы регистрации.

### Cursor

Добавьте в `~/.cursor/mcp.json`:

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

Настройки, включите **Режим разработчика**, затем добавьте удалённый MCP-коннектор с указанным выше URL. Он также работает как коннектор `search` / `fetch` для корпоративных знаний и глубоких исследований.

### Grok (xAI)

`grok.com/connectors`, **New Connector**, **Custom**, затем вставьте указанный выше URL. Grok обнаруживает инструменты автоматически.

### Gemini (Gemini CLI)

Добавьте тот же URL в блок `mcpServers` в файле `settings.json` для Gemini CLI:

```json
{
  "mcpServers": {
    "singchat": {
      "url": "https://mcp.singchat.org"
    }
  }
}
```

В потребительском приложении Gemini пока нет кнопки «добавить MCP», поэтому используйте Gemini CLI.

### Любой клиент, работающий только через stdio

```bash
npx mcp-remote https://mcp.singchat.org
```

> **Работает не только в командной строке.** MCP, это просто HTTPS-конечная точка, поэтому он работает везде, где клиентское приложение поддерживает MCP, включая **Claude Desktop (Mac/Windows)**, **ChatGPT desktop**, **claude.ai** и **ChatGPT в вебе**. Используйте тот же URL, `https://mcp.singchat.org`.

---

## Что вы можете делать

После подключения ваш ассистент получает 17 инструментов. Каждый инструмент действует только в рамках рабочего пространства, привязанного к вашему API-ключу, аргумент арендатора (tenant) никогда не принимается.

| Инструмент | Что он делает |
| --- | --- |
| `singchat_setup` | Создаёт бесплатное рабочее пространство и возвращает данные для входа в панель (email + пароль), фрагмент для встраивания на сайт и API-ключ (без регистрации) |
| `get_embed_snippet` | Получает код встраивания HTML / React / Next для вашего рабочего пространства |
| `claim_account` | Получает ссылку для присвоения рабочего пространства, созданного из вашего редактора |
| `list_conversations` / `get_conversation` | Просмотр и чтение диалогов с посетителями |
| `reply_to_conversation` / `resolve_conversation` | Отвечайте вживую и закрывайте цепочки, не покидая редактор |
| `add_knowledge` | Сканирует сайт или добавляет пары «вопрос-ответ» для обучения AI (RAG) |
| `list_knowledge` / `search_knowledge` | Проверяет статус обучения и извлекает знания |
| `configure_agent` / `set_keywords` | Настройка AI-агента, модели, промпта и автоответов по ключевым словам |
| `manage_faq` | Создание / обновление / удаление элементов FAQ |
| `get_analytics` | Статистика по диалогам, сообщениям и решённым обращениям |
| `search` / `fetch` | OpenAI-совместимые инструменты, чтобы тот же URL работал как коннектор ChatGPT |
| `ping` | Проверка работоспособности |

---

## Почему SingChat

- **Бесплатный тариф, без регистрации** для старта. Процесс `singchat_setup` мгновенно создаёт реальное рабочее пространство.
- **AI-агент поддержки** с обучением через сканирование сайта и пары «вопрос-ответ» (RAG), правилами по ключевым словам и передачей оператору.
- **Встраивание на любой платформе.** Нативные SDK для Web, iOS, Android, React Native и Flutter, полноэкранное встраивание через WebView, которое добавляет SingChat в любое мобильное или десктопное приложение (подключитесь один раз, дальше обновляется автоматически), веб-виджет из одного тега скрипта для любого сайта, а также каналы Telegram / WhatsApp.
- **13 языков**, white-label брендинг и размещённая платформа, ничего не нужно хостить самостоятельно.

## Ссылки

- **Лендинг:** https://mcp.singchat.org
- **Документация:** https://singchat.org/docs/mcp
- **MCP Registry:** [`org.singchat/singchat`](https://registry.modelcontextprotocol.io/?search=org.singchat)
- **Веб-сайт:** https://singchat.org

## Лицензия

MIT, см. [LICENSE](./LICENSE). Этот репозиторий содержит публичный манифест, примеры и документацию для размещённого сервера SingChat MCP.
