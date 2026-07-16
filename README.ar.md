[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Français](./README.fr.md) | [Português](./README.pt.md) | [Español](./README.es.md) | **العربية** | [Русский](./README.ru.md) | [ไทย](./README.th.md) | [हिन्दी](./README.hi.md) | [اردو](./README.ur.md)

# SingChat MCP

> دردشة مباشرة مجانية + وكيل دعم بالذكاء الاصطناعي لموقعك. جهّزه من **Claude Code أو Cursor أو ChatGPT أو Grok أو Gemini**. بدون تسجيل.

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-org.singchat%2Fsingchat-6E56CF)](https://registry.modelcontextprotocol.io/?search=org.singchat)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

**نقطة النهاية:** `https://mcp.singchat.org`

يتيح SingChat MCP لأي مساعد ذكاء اصطناعي يدعم MCP إنشاء مساحة عمل SingChat مجانية، ووضع أداة دردشة مباشرة على موقعك، ثم إدارة المحادثات وتدريب الذكاء الاصطناعي وقراءة التحليلات، كل ذلك من محررك أو تطبيق الدردشة لديك. أمر واحد، وبدون أي تسجيل.

صفحة الهبوط: **https://mcp.singchat.org**

---

## لقطات الشاشة

[![SingChat live chat widget embedded in a web app dashboard](./assets/singchat-live-chat-widget.png)](https://singchat.org)
*أداة الدردشة المباشرة من SingChat، مضمّنة في منتج حقيقي بوسم سكربت واحد.*

[![SingChat AI support agent answering a customer question in the chat widget](./assets/singchat-ai-support-agent.png)](https://singchat.org)
*يجيب وكيل الدعم بالذكاء الاصطناعي عن أسئلة العملاء فورًا ويحوّلها إلى موظف بشري عند الحاجة.*

[![SingChat in-widget help center with self-service articles and FAQ](./assets/singchat-help-center-articles.png)](https://singchat.org)
*مركز مساعدة مدمج يضع مقالات الخدمة الذاتية والأسئلة الشائعة داخل الأداة مباشرة.*

[![SingChat knowledge base search inside the chat widget](./assets/singchat-knowledge-base-search.png)](https://singchat.org)
*بحث فوري في قاعدة المعرفة يتيح للزوار إيجاد الإجابات بأنفسهم.*

---

## البدء السريع

### Claude Code

```bash
claude mcp add --transport http singchat https://mcp.singchat.org
```

ثم اطلب من مساعدك ببساطة: *"جهّز SingChat لموقعي."* سيشغّل `singchat_setup`، الذي ينشئ مساحة عمل مجانية ويسلّمك، داخل الدردشة، **بيانات دخول جاهزة للاستخدام إلى لوحة التحكم (البريد الإلكتروني + كلمة مرور مؤقتة + رابط الدخول)**، ومقتطف تضمين جاهزًا للّصق، ومفتاح API الخاص بك. سجّل الدخول على https://singchat.org/login بهذه البيانات للوصول إلى لوحة التحكم الكاملة، ثم غيّر البريد الإلكتروني وكلمة المرور من الإعدادات. كل هذا يتولاه الذكاء الاصطناعي، بدون أي نموذج تسجيل.

### Cursor

أضف إلى `~/.cursor/mcp.json`:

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

من الإعدادات، فعّل **وضع المطور (Developer mode)**، ثم أضف موصّل MCP بعيدًا باستخدام الرابط أعلاه. كما يعمل موصّل `search` / `fetch` لمعرفة الشركة والبحث المعمّق.

### Grok (xAI)

`grok.com/connectors`، **New Connector**، **Custom**، ثم الصق الرابط أعلاه. يكتشف Grok الأدوات تلقائيًا.

### Gemini (Gemini CLI)

أضف الرابط نفسه إلى كتلة `mcpServers` في ملف `settings.json` الخاص بـ Gemini CLI:

```json
{
  "mcpServers": {
    "singchat": {
      "url": "https://mcp.singchat.org"
    }
  }
}
```

تطبيق Gemini الاستهلاكي لا يحتوي بعد على زر "إضافة MCP"، لذا استخدم Gemini CLI.

### أي عميل يدعم stdio فقط

```bash
npx mcp-remote https://mcp.singchat.org
```

> **يعمل خارج سطر الأوامر أيضًا.** إن MCP مجرد نقطة نهاية HTTPS، لذا فهو يعمل أيضًا حيثما يدعم تطبيق العميل بروتوكول MCP، بما في ذلك **Claude Desktop (Mac/Windows)** و**ChatGPT desktop** و**claude.ai** و**ChatGPT على الويب**. استخدم الرابط نفسه، `https://mcp.singchat.org`.

---

## ما الذي يمكنك فعله

بمجرد الاتصال، يحصل مساعدك على 17 أداة. تعمل كل أداة فقط على مساحة العمل المرتبطة بمفتاح API الخاص بك، ولا يُقبل أبدًا أي وسيط للمستأجر (tenant).

| الأداة | ما الذي تفعله |
| --- | --- |
| `singchat_setup` | إنشاء مساحة عمل مجانية وإرجاع بيانات دخول لوحة التحكم (البريد الإلكتروني + كلمة المرور)، ومقتطف تضمين الموقع، ومفتاح API (بدون تسجيل) |
| `get_embed_snippet` | الحصول على كود تضمين HTML / React / Next لمساحة عملك |
| `claim_account` | الحصول على رابط للمطالبة بمساحة عمل أُنشئت من محررك |
| `list_conversations` / `get_conversation` | تصفح وقراءة محادثات الزوار |
| `reply_to_conversation` / `resolve_conversation` | الرد المباشر وإغلاق المحادثات دون مغادرة محررك |
| `add_knowledge` | زحف موقع إلكتروني أو إضافة أزواج أسئلة وأجوبة لتدريب الذكاء الاصطناعي (RAG) |
| `list_knowledge` / `search_knowledge` | فحص حالة التدريب واسترجاع المعرفة |
| `configure_agent` / `set_keywords` | ضبط وكيل الذكاء الاصطناعي والنموذج والموجّه والردود التلقائية بالكلمات المفتاحية |
| `manage_faq` | إنشاء / تحديث / حذف عناصر الأسئلة الشائعة |
| `get_analytics` | إحصاءات المحادثات والرسائل والحلول |
| `search` / `fetch` | أدوات متوافقة مع OpenAI بحيث يعمل الرابط نفسه كموصّل ChatGPT |
| `ping` | فحص الحالة |

---

## لماذا SingChat

- **خطة مجانية، بدون تسجيل** للبدء. يوفّر مسار `singchat_setup` مساحة عمل حقيقية على الفور.
- **وكيل دعم بالذكاء الاصطناعي** مع تدريب بزحف المواقع + أسئلة وأجوبة (RAG)، وقواعد الكلمات المفتاحية، والتحويل إلى موظف بشري.
- **التضمين على أي منصة.** حزم SDK أصلية للويب و iOS و Android و React Native و Flutter، وتضمين WebView بملء الشاشة يدمج SingChat في أي تطبيق للهاتف أو سطح المكتب (اتصل مرة واحدة، وسيتحدّث تلقائيًا)، وأداة ويب بوسم سكربت واحد لأي موقع، بالإضافة إلى قنوات Telegram / WhatsApp.
- **13 لغة**، وعلامة تجارية بيضاء (white-label)، ومنصة مُستضافة، لا شيء عليك استضافته بنفسك.

## روابط

- **صفحة الهبوط:** https://mcp.singchat.org
- **المستندات:** https://singchat.org/docs/mcp
- **سجل MCP:** [`org.singchat/singchat`](https://registry.modelcontextprotocol.io/?search=org.singchat)
- **الموقع:** https://singchat.org

## الترخيص

MIT، انظر [LICENSE](./LICENSE). يحتوي هذا المستودع على البيان العام والأمثلة والوثائق الخاصة بخادم SingChat MCP المُستضاف.
