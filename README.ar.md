[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Français](./README.fr.md) | [Português](./README.pt.md) | [Español](./README.es.md) | **العربية** | [Русский](./README.ru.md) | [ไทย](./README.th.md) | [हिन्दी](./README.hi.md) | [اردو](./README.ur.md)

# SingChat MCP

> دردشة مباشرة مجانية + وكيل دعم بالذكاء الاصطناعي لموقعك. جهّزه من **Claude Code أو Cursor أو ChatGPT أو Grok أو Gemini**. بدون تسجيل.

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-org.singchat%2Fsingchat-6E56CF)](https://registry.modelcontextprotocol.io/?search=org.singchat)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

**نقطة النهاية:** `https://mcp.singchat.org`

يتيح SingChat MCP لأي مساعد ذكاء اصطناعي يدعم MCP إنشاء مساحة عمل SingChat مجانية، ووضع أداة دردشة مباشرة على موقعك، ثم إدارة المحادثات وتدريب الذكاء الاصطناعي وقراءة التحليلات، كل ذلك من محررك أو تطبيق الدردشة لديك. أمر واحد للبدء، ثم طالب بمساحة العمل في متصفحك لتتمكن من إدارتها.

صفحة الهبوط: **https://mcp.singchat.org**

---

## البدء السريع

### Claude Code

```bash
claude mcp add --transport http singchat https://mcp.singchat.org
```

اطلب من مساعدك: *"جهّز SingChat لموقعي."* ينشئ `singchat_setup` مساحة عمل مجانية ويعيد مقتطف تضمين جاهزًا للّصق مع رابط مطالبة قصير الصلاحية ولمرة واحدة في المتصفح. افتح الرابط لاختيار بيانات الدخول بنفسك؛ وبعد المطالبة يعرض المتصفح مفتاح MCP مرة واحدة فقط. لا تُعاد كلمات المرور أو المفاتيح طويلة الأجل إلى النموذج ولا توضع في الرابط. تنتهي صلاحية الرابط بعد 15 دقيقة. بعد المطالبة، أضف المفتاح إلى إعدادات عميل MCP في الترويسة `Authorization: Bearer <MCP key>`، ولا تلصقه في المحادثة.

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

من الإعدادات، فعّل **وضع المطور (Developer mode)**، ثم أضف موصّل MCP بعيدًا باستخدام الرابط أعلاه. كما يعمل أيضًا كموصّل `search` / `fetch` لمعرفة الشركة والبحث المعمّق.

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

بمجرد الاتصال باستخدام مفتاح MCP الخاص بك، يحصل مساعدك على الأدوات أدناه. تعمل كل أداة فقط على مساحة العمل المرتبطة بمفتاح API الخاص بك، ولا يُقبل أبدًا أي وسيط للمستأجر (tenant).

| الأداة | ما الذي تفعله |
| --- | --- |
| `singchat_setup` | إنشاء مساحة عمل مجانية وإرجاع مقتطف التضمين مع رابط مطالبة قصير الصلاحية ولمرة واحدة في المتصفح |
| `get_embed_snippet` | الحصول على كود تضمين HTML / React / Next لمساحة عملك |
| `claim_account` | الحصول على رابط مطالبة جديد لمساحة عمل قديمة لم تُطالَب بها بعد ولديها مفتاح API |
| `list_conversations` / `get_conversation` | تصفح وقراءة محادثات الزوار |
| `reply_to_conversation` / `resolve_conversation` | الرد المباشر وإغلاق المحادثات دون مغادرة محررك |
| `add_knowledge` | زحف موقع إلكتروني أو إضافة أزواج أسئلة وأجوبة لتدريب الذكاء الاصطناعي (RAG) |
| `list_knowledge` / `search_knowledge` | فحص حالة التدريب واسترجاع المعرفة |
| `configure_agent` / `set_keywords` | ضبط وكيل الذكاء الاصطناعي والنموذج والموجّه، وإضافة ردود تلقائية بالكلمات المفتاحية (في الباقات التي تتضمنها) |
| `manage_faq` | إنشاء / تحديث / حذف عناصر الأسئلة الشائعة |
| `get_analytics` | إحصاءات المحادثات والرسائل والحلول |
| `search` / `fetch` | أدوات متوافقة مع OpenAI بحيث يعمل الرابط نفسه كموصّل ChatGPT |
| `ping` | فحص الحالة |

---

## لماذا SingChat

- **خطة مجانية، بدون تسجيل** للبدء. يوفّر مسار `singchat_setup` مساحة عمل حقيقية على الفور.
- **وكيل دعم بالذكاء الاصطناعي** مع تدريب بزحف المواقع + أسئلة وأجوبة (RAG)، وقواعد الكلمات المفتاحية، والتحويل إلى موظف بشري.
- **التضمين على أي منصة.** تضمين WebView بملء الشاشة يدمج SingChat في أي تطبيق للهاتف أو سطح المكتب (اتصل مرة واحدة، وسيتحدّث تلقائيًا)، وأداة ويب بوسم سكربت واحد لأي موقع، بالإضافة إلى قناة Telegram.
- **50 لغة**، وعلامة تجارية بيضاء (white-label)، ومنصة مُستضافة، لا شيء عليك استضافته بنفسك.

## روابط

- **صفحة الهبوط:** https://mcp.singchat.org
- **المستندات:** https://singchat.org/docs/mcp
- **سجل MCP:** [`org.singchat/singchat`](https://registry.modelcontextprotocol.io/?search=org.singchat)
- **الموقع:** https://singchat.org

## الترخيص

MIT، انظر [LICENSE](./LICENSE). يحتوي هذا المستودع على البيان العام والأمثلة والوثائق الخاصة بخادم SingChat MCP المُستضاف.
