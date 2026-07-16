[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Français](./README.fr.md) | [Português](./README.pt.md) | [Español](./README.es.md) | [العربية](./README.ar.md) | [Русский](./README.ru.md) | **ไทย** | [हिन्दी](./README.hi.md) | [اردو](./README.ur.md)

# SingChat MCP

> แชทสดฟรี พร้อมผู้ช่วยสนับสนุน AI สำหรับเว็บไซต์ของคุณ ตั้งค่าได้จาก **Claude Code, Cursor, ChatGPT, Grok หรือ Gemini** ไม่ต้องสมัครสมาชิก

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-org.singchat%2Fsingchat-6E56CF)](https://registry.modelcontextprotocol.io/?search=org.singchat)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

**Endpoint:** `https://mcp.singchat.org`

SingChat MCP ช่วยให้ผู้ช่วย AI ที่รองรับ MCP ทุกตัวสามารถสร้าง workspace ของ SingChat แบบฟรี วางวิดเจ็ตแชทสดลงบนเว็บไซต์ของคุณ จากนั้นจัดการบทสนทนา ฝึก AI และอ่านข้อมูลวิเคราะห์ ทั้งหมดนี้ทำได้จากโปรแกรมแก้ไขโค้ดหรือแอปแชทของคุณ คำสั่งเดียว ไม่ต้องสมัครสมาชิก

หน้าแลนดิ้ง: **https://mcp.singchat.org**

---

## ภาพหน้าจอ

[![SingChat live chat widget embedded in a web app dashboard](./assets/singchat-live-chat-widget.png)](https://singchat.org)
*วิดเจ็ตแชทสด SingChat ฝังอยู่ในผลิตภัณฑ์จริงด้วยสคริปต์แท็กเพียงบรรทัดเดียว*

[![SingChat AI support agent answering a customer question in the chat widget](./assets/singchat-ai-support-agent.png)](https://singchat.org)
*ผู้ช่วยสนับสนุน AI ตอบคำถามลูกค้าได้ทันที และส่งต่อให้เจ้าหน้าที่เมื่อจำเป็น*

[![SingChat in-widget help center with self-service articles and FAQ](./assets/singchat-help-center-articles.png)](https://singchat.org)
*ศูนย์ช่วยเหลือในตัววางบทความบริการตนเองและ FAQ ไว้ในวิดเจ็ตโดยตรง*

[![SingChat knowledge base search inside the chat widget](./assets/singchat-knowledge-base-search.png)](https://singchat.org)
*การค้นหาฐานความรู้แบบทันทีช่วยให้ผู้เข้าชมค้นหาคำตอบได้ด้วยตนเอง*

---

## เริ่มต้นอย่างรวดเร็ว

### Claude Code

```bash
claude mcp add --transport http singchat https://mcp.singchat.org
```

จากนั้นเพียงบอกผู้ช่วยของคุณว่า *"ตั้งค่า SingChat ให้เว็บไซต์ของฉัน"* มันจะรัน `singchat_setup` ซึ่งจะสร้าง workspace แบบฟรีและส่งให้คุณในแชท ได้แก่ **ข้อมูลเข้าสู่ระบบแดชบอร์ดที่พร้อมใช้งาน (อีเมล + รหัสผ่านชั่วคราว + URL สำหรับเข้าสู่ระบบ)** สคริปต์ embed ที่พร้อมวาง และ API key ของคุณ เข้าสู่ระบบที่ https://singchat.org/login ด้วยข้อมูลเหล่านั้นเพื่อเข้าถึงแดชบอร์ดแบบเต็ม จากนั้นเปลี่ยนอีเมลและรหัสผ่านในหน้า Settings ทั้งหมดนี้ทำโดย AI ไม่มีแบบฟอร์มสมัครสมาชิก

### Cursor

เพิ่มลงใน `~/.cursor/mcp.json`:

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

ไปที่ Settings เปิด **Developer mode** จากนั้นเพิ่ม MCP connector แบบรีโมทด้วย URL ด้านบน นอกจากนี้ยังใช้เป็น connector แบบ `search` / `fetch` สำหรับความรู้ขององค์กรและการค้นคว้าเชิงลึกได้ด้วย

### Grok (xAI)

`grok.com/connectors`, **New Connector**, **Custom** จากนั้นวาง URL ด้านบน Grok จะค้นพบเครื่องมือเหล่านั้นโดยอัตโนมัติ

### Gemini (Gemini CLI)

เพิ่ม URL เดียวกันนี้ลงในบล็อก `mcpServers` ในไฟล์ `settings.json` ของ Gemini CLI:

```json
{
  "mcpServers": {
    "singchat": {
      "url": "https://mcp.singchat.org"
    }
  }
}
```

แอป Gemini สำหรับผู้ใช้ทั่วไปยังไม่มีปุ่ม "add MCP" ดังนั้นให้ใช้ Gemini CLI

### ไคลเอนต์ที่รองรับ stdio เท่านั้น

```bash
npx mcp-remote https://mcp.singchat.org
```

> **ใช้ได้มากกว่าแค่บรรทัดคำสั่ง** MCP เป็นเพียง HTTPS endpoint ดังนั้นมันจึงใช้ได้ทุกที่ที่แอปไคลเอนต์รองรับ MCP รวมถึง **Claude Desktop (Mac/Windows)**, **ChatGPT desktop**, **claude.ai** และ **ChatGPT บนเว็บ** ใช้ URL เดียวกันคือ `https://mcp.singchat.org`

---

## สิ่งที่คุณทำได้

เมื่อเชื่อมต่อแล้ว ผู้ช่วยของคุณจะได้รับเครื่องมือ 17 อย่าง เครื่องมือทุกตัวทำงานเฉพาะกับ workspace ที่ผูกกับ API key ของคุณเท่านั้น ไม่มีการรับอาร์กิวเมนต์ tenant ใดๆ ทั้งสิ้น

| เครื่องมือ | หน้าที่ |
| --- | --- |
| `singchat_setup` | สร้าง workspace แบบฟรีและคืนค่าข้อมูลเข้าสู่ระบบแดชบอร์ด (อีเมล + รหัสผ่าน), สคริปต์ embed สำหรับเว็บไซต์ และ API key (ไม่ต้องสมัครสมาชิก) |
| `get_embed_snippet` | รับโค้ด embed แบบ HTML / React / Next สำหรับ workspace ของคุณ |
| `claim_account` | รับลิงก์เพื่อรับสิทธิ์ workspace ที่สร้างจากโปรแกรมแก้ไขโค้ดของคุณ |
| `list_conversations` / `get_conversation` | เรียกดูและอ่านบทสนทนาของผู้เข้าชม |
| `reply_to_conversation` / `resolve_conversation` | ตอบกลับแบบสดและปิดเธรดโดยไม่ต้องออกจากโปรแกรมแก้ไขโค้ดของคุณ |
| `add_knowledge` | รวบรวมข้อมูลจากเว็บไซต์หรือเพิ่มคู่ถามตอบเพื่อฝึก AI (RAG) |
| `list_knowledge` / `search_knowledge` | ตรวจสอบสถานะการฝึกและดึงข้อมูลความรู้ |
| `configure_agent` / `set_keywords` | ปรับแต่งผู้ช่วย AI, โมเดล, พรอมต์ และการตอบกลับอัตโนมัติตามคำสำคัญ |
| `manage_faq` | สร้าง / อัปเดต / ลบรายการ FAQ |
| `get_analytics` | สถิติบทสนทนา, ข้อความ และการแก้ไขปัญหา |
| `search` / `fetch` | เครื่องมือที่เข้ากันได้กับ OpenAI เพื่อให้ URL เดียวกันใช้เป็น ChatGPT connector ได้ |
| `ping` | ตรวจสอบสถานะการทำงาน |

---

## ทำไมต้อง SingChat

- **แพ็กเกจฟรี ไม่ต้องสมัครสมาชิก** เพื่อเริ่มต้น ขั้นตอน `singchat_setup` จะจัดเตรียม workspace จริงให้ทันที
- **ผู้ช่วยสนับสนุน AI** พร้อมการรวบรวมข้อมูลจากเว็บไซต์ + การฝึกด้วยถามตอบ (RAG), กฎคำสำคัญ และการส่งต่อให้เจ้าหน้าที่
- **ฝังลงได้ทุกแพลตฟอร์ม** มี SDK เนทีฟสำหรับ Web, iOS, Android, React Native และ Flutter, การฝังแบบ WebView เต็มหน้าจอที่วาง SingChat ลงในแอปมือถือหรือเดสก์ท็อปใดก็ได้ (เชื่อมต่อครั้งเดียว แล้วอัปเดตอัตโนมัติ), วิดเจ็ตเว็บที่ใช้สคริปต์แท็กเดียวสำหรับเว็บไซต์ใดก็ได้ พร้อมช่องทาง Telegram / WhatsApp
- **13 ภาษา**, การปรับแบรนด์แบบ white-label และแพลตฟอร์มที่โฮสต์ให้ ไม่ต้องโฮสต์เอง

## ลิงก์

- **หน้าแลนดิ้ง:** https://mcp.singchat.org
- **เอกสาร:** https://singchat.org/docs/mcp
- **MCP Registry:** [`org.singchat/singchat`](https://registry.modelcontextprotocol.io/?search=org.singchat)
- **เว็บไซต์:** https://singchat.org

## สัญญาอนุญาต

MIT, ดูที่ [LICENSE](./LICENSE) ที่เก็บโค้ดนี้เก็บ manifest สาธารณะ, ตัวอย่าง และเอกสารสำหรับเซิร์ฟเวอร์ SingChat MCP ที่โฮสต์ให้
