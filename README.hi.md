[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Français](./README.fr.md) | [Português](./README.pt.md) | [Español](./README.es.md) | [العربية](./README.ar.md) | [Русский](./README.ru.md) | [ไทย](./README.th.md) | **हिन्दी** | [اردو](./README.ur.md)

# SingChat MCP

> आपकी वेबसाइट के लिए मुफ़्त लाइव चैट + AI सपोर्ट एजेंट। इसे **Claude Code, Cursor, ChatGPT, Grok, या Gemini** से सेट अप करें। कोई साइनअप नहीं।

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-org.singchat%2Fsingchat-6E56CF)](https://registry.modelcontextprotocol.io/?search=org.singchat)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

**एंडपॉइंट:** `https://mcp.singchat.org`

SingChat MCP किसी भी MCP-सक्षम AI असिस्टेंट को एक मुफ़्त SingChat workspace बनाने, आपकी वेबसाइट पर एक लाइव-चैट विजेट लगाने, और फिर बातचीत प्रबंधित करने, AI को प्रशिक्षित करने, तथा एनालिटिक्स पढ़ने देता है, यह सब आपके एडिटर या चैट ऐप से। एक कमांड, शून्य साइनअप।

लैंडिंग पेज: **https://mcp.singchat.org**

---

## स्क्रीनशॉट

[![SingChat live chat widget embedded in a web app dashboard](./assets/singchat-live-chat-widget.png)](https://singchat.org)
*SingChat लाइव चैट विजेट, एक ही स्क्रिप्ट टैग के साथ किसी वास्तविक उत्पाद में एम्बेड किया गया।*

[![SingChat AI support agent answering a customer question in the chat widget](./assets/singchat-ai-support-agent.png)](https://singchat.org)
*AI सपोर्ट एजेंट ग्राहक के सवालों का तुरंत जवाब देता है और ज़रूरत पड़ने पर बातचीत मानव को सौंप देता है।*

[![SingChat in-widget help center with self-service articles and FAQ](./assets/singchat-help-center-articles.png)](https://singchat.org)
*एक अंतर्निहित हेल्प सेंटर स्व-सेवा लेख और FAQ को सीधे विजेट के भीतर रखता है।*

[![SingChat knowledge base search inside the chat widget](./assets/singchat-knowledge-base-search.png)](https://singchat.org)
*तुरंत ज्ञान-आधार खोज विज़िटर को खुद ही जवाब ढूँढने देती है।*

---

## त्वरित शुरुआत

### Claude Code

```bash
claude mcp add --transport http singchat https://mcp.singchat.org
```

फिर बस अपने असिस्टेंट से कहें: *"मेरी वेबसाइट के लिए SingChat सेट अप करो।"* यह `singchat_setup` चलाता है, जो एक मुफ़्त workspace बनाता है और आपको, चैट में ही, एक **तुरंत उपयोग के लिए तैयार डैशबोर्ड लॉगिन (email + अस्थायी password + लॉगिन URL)**, चिपकाने के लिए तैयार एक embed स्निपेट, और आपकी API key देता है। इन विवरणों के साथ https://singchat.org/login पर लॉगिन करके पूरे डैशबोर्ड तक पहुँचें, फिर Settings में जाकर email और password बदल लें। यह पूरा काम AI करता है, कोई साइनअप फ़ॉर्म नहीं।

### Cursor

`~/.cursor/mcp.json` में जोड़ें:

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

Settings में जाएँ, **Developer mode** चालू करें, फिर ऊपर दिए URL के साथ एक remote MCP connector जोड़ें। यह कंपनी ज्ञान और गहन शोध के लिए एक `search` / `fetch` connector के रूप में भी काम करता है।

### Grok (xAI)

`grok.com/connectors`, **New Connector**, **Custom**, फिर ऊपर दिया URL चिपकाएँ। Grok टूल्स को अपने आप खोज लेता है।

### Gemini (Gemini CLI)

Gemini CLI के `settings.json` में `mcpServers` ब्लॉक में वही URL जोड़ें:

```json
{
  "mcpServers": {
    "singchat": {
      "url": "https://mcp.singchat.org"
    }
  }
}
```

उपभोक्ता Gemini ऐप में अभी "add MCP" बटन नहीं है, इसलिए Gemini CLI का उपयोग करें।

### कोई भी केवल-stdio क्लाइंट

```bash
npx mcp-remote https://mcp.singchat.org
```

> **कमांड लाइन से परे भी काम करता है।** MCP बस एक HTTPS एंडपॉइंट है, इसलिए यह वहाँ भी काम करता है जहाँ क्लाइंट ऐप MCP का समर्थन करता है, जिसमें **Claude Desktop (Mac/Windows)**, **ChatGPT desktop**, **claude.ai**, और **ChatGPT on the web** शामिल हैं। वही URL, `https://mcp.singchat.org`, इस्तेमाल करें।

---

## आप क्या कर सकते हैं

कनेक्ट होने के बाद, आपके असिस्टेंट को 17 टूल मिलते हैं। हर टूल केवल उसी workspace पर काम करता है जो आपकी API key से बंधा है, कोई tenant आर्गुमेंट कभी स्वीकार नहीं किया जाता।

| टूल | यह क्या करता है |
| --- | --- |
| `singchat_setup` | एक मुफ़्त workspace बनाएँ और एक डैशबोर्ड लॉगिन (email + password), वेबसाइट embed स्निपेट, तथा एक API key लौटाएँ (कोई साइनअप नहीं) |
| `get_embed_snippet` | अपने workspace के लिए HTML / React / Next embed कोड प्राप्त करें |
| `claim_account` | अपने एडिटर से बनाए गए workspace को क्लेम करने के लिए एक लिंक प्राप्त करें |
| `list_conversations` / `get_conversation` | विज़िटर बातचीत को ब्राउज़ करें और पढ़ें |
| `reply_to_conversation` / `resolve_conversation` | अपने एडिटर से बाहर निकले बिना लाइव जवाब दें और थ्रेड बंद करें |
| `add_knowledge` | AI को प्रशिक्षित करने के लिए किसी वेबसाइट को क्रॉल करें या Q&A जोड़े जोड़ें (RAG) |
| `list_knowledge` / `search_knowledge` | प्रशिक्षण स्थिति जाँचें और ज्ञान प्राप्त करें |
| `configure_agent` / `set_keywords` | AI एजेंट, मॉडल, प्रॉम्प्ट, और कीवर्ड स्वतः-जवाब को ट्यून करें |
| `manage_faq` | FAQ आइटम बनाएँ / अपडेट करें / हटाएँ |
| `get_analytics` | बातचीत, संदेश, और समाधान आँकड़े |
| `search` / `fetch` | OpenAI-संगत टूल ताकि वही URL एक ChatGPT connector के रूप में काम करे |
| `ping` | स्वास्थ्य जाँच |

---

## SingChat क्यों

- **मुफ़्त टियर, कोई साइनअप नहीं** शुरू करने के लिए। `singchat_setup` फ़्लो तुरंत एक वास्तविक workspace प्रावधान करता है।
- **AI सपोर्ट एजेंट** वेबसाइट-क्रॉल + Q&A प्रशिक्षण (RAG), कीवर्ड नियम, और मानव को हस्तांतरण के साथ।
- **किसी भी प्लेटफ़ॉर्म पर एम्बेड करें।** Web, iOS, Android, React Native, और Flutter के लिए नेटिव SDK, एक फ़ुल-स्क्रीन WebView embed जो SingChat को किसी भी मोबाइल या डेस्कटॉप ऐप में डाल देता है (एक बार कनेक्ट करें, यह अपने आप अपडेट होता है), किसी भी साइट के लिए एक-स्क्रिप्ट-टैग वेब विजेट, साथ ही Telegram / WhatsApp चैनल।
- **13 भाषाएँ**, व्हाइट-लेबल ब्रांडिंग, और एक होस्टेड प्लेटफ़ॉर्म, स्वयं-होस्ट करने के लिए कुछ नहीं।

## लिंक

- **लैंडिंग:** https://mcp.singchat.org
- **दस्तावेज़:** https://singchat.org/docs/mcp
- **MCP Registry:** [`org.singchat/singchat`](https://registry.modelcontextprotocol.io/?search=org.singchat)
- **वेबसाइट:** https://singchat.org

## लाइसेंस

MIT, देखें [LICENSE](./LICENSE)। यह रिपॉज़िटरी होस्टेड SingChat MCP सर्वर के लिए सार्वजनिक मैनिफ़ेस्ट, उदाहरण, और दस्तावेज़ रखती है।
