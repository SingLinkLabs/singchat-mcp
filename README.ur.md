[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Français](./README.fr.md) | [Português](./README.pt.md) | [Español](./README.es.md) | [العربية](./README.ar.md) | [Русский](./README.ru.md) | [ไทย](./README.th.md) | [हिन्दी](./README.hi.md) | **اردو**

# SingChat MCP

> آپ کی ویب سائٹ کے لیے مفت لائیو چیٹ اور AI سپورٹ ایجنٹ۔ اسے **Claude Code، Cursor، ChatGPT، Grok، یا Gemini** سے سیٹ اپ کریں۔ کوئی سائن اپ نہیں۔

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-org.singchat%2Fsingchat-6E56CF)](https://registry.modelcontextprotocol.io/?search=org.singchat)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

**Endpoint:** `https://mcp.singchat.org`

SingChat MCP کسی بھی MCP کی صلاحیت رکھنے والے AI اسسٹنٹ کو یہ سہولت دیتا ہے کہ وہ ایک مفت SingChat ورک اسپیس بنائے، آپ کی ویب سائٹ پر ایک لائیو چیٹ ویجٹ لگائے، اور پھر گفتگو کا انتظام کرے، AI کو تربیت دے، اور تجزیات پڑھے، یہ سب کچھ آپ کے ایڈیٹر یا چیٹ ایپ سے۔ ایک کمانڈ، صفر سائن اپ۔

لینڈنگ پیج: **https://mcp.singchat.org**

---

## اسکرین شاٹس

[![SingChat live chat widget embedded in a web app dashboard](./assets/singchat-live-chat-widget.png)](https://singchat.org)
*SingChat لائیو چیٹ ویجٹ، جو صرف ایک اسکرپٹ ٹیگ کے ساتھ ایک حقیقی پروڈکٹ میں ایمبیڈ کیا گیا ہے۔*

[![SingChat AI support agent answering a customer question in the chat widget](./assets/singchat-ai-support-agent.png)](https://singchat.org)
*AI سپورٹ ایجنٹ گاہکوں کے سوالات کا فوری جواب دیتا ہے اور ضرورت پڑنے پر بات انسان کے حوالے کر دیتا ہے۔*

[![SingChat in-widget help center with self-service articles and FAQ](./assets/singchat-help-center-articles.png)](https://singchat.org)
*ایک بلٹ اِن ہیلپ سینٹر خود خدمتی مضامین اور FAQ کو براہ راست ویجٹ کے اندر رکھتا ہے۔*

[![SingChat knowledge base search inside the chat widget](./assets/singchat-knowledge-base-search.png)](https://singchat.org)
*فوری نالج بیس تلاش زائرین کو خود اپنے جوابات تلاش کرنے کی سہولت دیتی ہے۔*

---

## فوری آغاز

### Claude Code

```bash
claude mcp add --transport http singchat https://mcp.singchat.org
```

پھر بس اپنے اسسٹنٹ سے کہیں: *"میری ویب سائٹ کے لیے SingChat سیٹ اپ کرو۔"* یہ `singchat_setup` چلاتا ہے، جو ایک مفت ورک اسپیس بناتا ہے اور آپ کو چیٹ میں ایک **فوری استعمال کے لیے تیار ڈیش بورڈ لاگ اِن (ای میل + عارضی پاس ورڈ + لاگ اِن URL)**، فوری پیسٹ کرنے کے لیے تیار ایمبیڈ سنیپٹ، اور آپ کی API کلید فراہم کرتا ہے۔ ان تفصیلات کے ساتھ https://singchat.org/login پر لاگ اِن کریں تاکہ مکمل ڈیش بورڈ تک پہنچ سکیں، پھر Settings کے تحت ای میل اور پاس ورڈ تبدیل کریں۔ یہ سب کچھ AI کرتا ہے، کوئی سائن اپ فارم نہیں۔

### Cursor

`~/.cursor/mcp.json` میں شامل کریں:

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

Settings میں جائیں، **Developer mode** فعال کریں، پھر اوپر دیے گئے URL کے ساتھ ایک ریموٹ MCP کنیکٹر شامل کریں۔ یہ کمپنی کے علم اور گہری تحقیق کے لیے `search` / `fetch` کنیکٹر کے طور پر بھی کام کرتا ہے۔

### Grok (xAI)

`grok.com/connectors`، **New Connector**، **Custom**، پھر اوپر دیا گیا URL پیسٹ کریں۔ Grok خودکار طور پر ٹولز دریافت کر لیتا ہے۔

### Gemini (Gemini CLI)

Gemini CLI کے `settings.json` میں `mcpServers` بلاک میں وہی URL شامل کریں:

```json
{
  "mcpServers": {
    "singchat": {
      "url": "https://mcp.singchat.org"
    }
  }
}
```

صارفین کے لیے دستیاب Gemini ایپ میں ابھی تک کوئی "add MCP" بٹن نہیں ہے، اس لیے Gemini CLI استعمال کریں۔

### کوئی بھی صرف stdio کلائنٹ

```bash
npx mcp-remote https://mcp.singchat.org
```

> **کمانڈ لائن سے آگے بھی کام کرتا ہے۔** MCP صرف ایک HTTPS اینڈ پوائنٹ ہے، اس لیے یہ ہر اُس جگہ بھی کام کرتا ہے جہاں کلائنٹ ایپ MCP کو سپورٹ کرتی ہے، بشمول **Claude Desktop (Mac/Windows)**، **ChatGPT desktop**، **claude.ai**، اور **ChatGPT on the web**۔ وہی URL استعمال کریں، `https://mcp.singchat.org`۔

---

## آپ کیا کر سکتے ہیں

جڑ جانے کے بعد، آپ کے اسسٹنٹ کو 17 ٹولز مل جاتے ہیں۔ ہر ٹول صرف اُسی ورک اسپیس پر عمل کرتا ہے جو آپ کی API کلید سے منسلک ہے، کوئی ٹیننٹ آرگیومنٹ کبھی قبول نہیں کیا جاتا۔

| ٹول | یہ کیا کرتا ہے |
| --- | --- |
| `singchat_setup` | ایک مفت ورک اسپیس بنائیں اور ایک ڈیش بورڈ لاگ اِن (ای میل + پاس ورڈ)، ویب سائٹ ایمبیڈ سنیپٹ، اور ایک API کلید واپس کریں (کوئی سائن اپ نہیں) |
| `get_embed_snippet` | اپنی ورک اسپیس کے لیے HTML / React / Next ایمبیڈ کوڈ حاصل کریں |
| `claim_account` | اپنے ایڈیٹر سے بنائی گئی ورک اسپیس کا دعویٰ کرنے کے لیے ایک لنک حاصل کریں |
| `list_conversations` / `get_conversation` | زائرین کی گفتگو دیکھیں اور پڑھیں |
| `reply_to_conversation` / `resolve_conversation` | اپنا ایڈیٹر چھوڑے بغیر لائیو جواب دیں اور تھریڈز بند کریں |
| `add_knowledge` | AI کو تربیت دینے کے لیے کسی ویب سائٹ کو کرال کریں یا سوال و جواب کے جوڑے شامل کریں (RAG) |
| `list_knowledge` / `search_knowledge` | تربیت کی صورتحال کا جائزہ لیں اور علم حاصل کریں |
| `configure_agent` / `set_keywords` | AI ایجنٹ، ماڈل، پرامپٹ، اور کلیدی الفاظ کے خودکار جوابات کو ترتیب دیں |
| `manage_faq` | FAQ آئٹمز بنائیں / اپ ڈیٹ کریں / حذف کریں |
| `get_analytics` | گفتگو، پیغام، اور حل شدہ معاملات کے اعداد و شمار |
| `search` / `fetch` | OpenAI کے ساتھ مطابقت رکھنے والے ٹولز تاکہ وہی URL ایک ChatGPT کنیکٹر کے طور پر کام کرے |
| `ping` | صحت کی جانچ |

---

## SingChat کیوں

- **مفت ٹیئر، کوئی سائن اپ نہیں** شروع کرنے کے لیے۔ `singchat_setup` کا عمل فوری طور پر ایک حقیقی ورک اسپیس مہیا کر دیتا ہے۔
- **AI سپورٹ ایجنٹ** جس میں ویب سائٹ کرال + سوال و جواب کی تربیت (RAG)، کلیدی الفاظ کے قواعد، اور انسان کو منتقلی شامل ہے۔
- **کسی بھی پلیٹ فارم پر ایمبیڈ کریں۔** Web، iOS، Android، React Native، اور Flutter کے لیے مقامی SDK، ایک فل اسکرین WebView ایمبیڈ جو SingChat کو کسی بھی موبائل یا ڈیسک ٹاپ ایپ میں شامل کر دیتا ہے (ایک بار جوڑیں، یہ خودکار طور پر اپ ڈیٹ ہوتا رہتا ہے)، کسی بھی سائٹ کے لیے ایک اسکرپٹ ٹیگ والا ویب ویجٹ، اور اس کے ساتھ Telegram / WhatsApp چینلز۔
- **13 زبانیں**، وائٹ لیبل برانڈنگ، اور ایک ہوسٹڈ پلیٹ فارم، خود ہوسٹ کرنے کے لیے کچھ نہیں۔

## لنکس

- **لینڈنگ:** https://mcp.singchat.org
- **دستاویزات:** https://singchat.org/docs/mcp
- **MCP Registry:** [`org.singchat/singchat`](https://registry.modelcontextprotocol.io/?search=org.singchat)
- **ویب سائٹ:** https://singchat.org

## لائسنس

MIT، [LICENSE](./LICENSE) دیکھیں۔ اس ریپوزٹری میں ہوسٹڈ SingChat MCP سرور کے لیے عوامی مینی فیسٹ، مثالیں، اور دستاویزات موجود ہیں۔
