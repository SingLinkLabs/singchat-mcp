[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Français](./README.fr.md) | [Português](./README.pt.md) | [Español](./README.es.md) | [العربية](./README.ar.md) | [Русский](./README.ru.md) | **ไทย** | [हिन्दी](./README.hi.md) | [اردو](./README.ur.md)

# SingChat MCP

> แชทสดฟรี พร้อมผู้ช่วยสนับสนุน AI สำหรับเว็บไซต์ของคุณ ตั้งค่าได้จาก **Claude Code, Cursor, ChatGPT, Grok หรือ Gemini** ไม่ต้องสมัครสมาชิก

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-org.singchat%2Fsingchat-6E56CF)](https://registry.modelcontextprotocol.io/?search=org.singchat)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

**Endpoint:** `https://mcp.singchat.org`

SingChat MCP ช่วยให้ผู้ช่วย AI ที่รองรับ MCP ทุกตัวสามารถสร้าง workspace ของ SingChat แบบฟรี วางวิดเจ็ตแชทสดลงบนเว็บไซต์ของคุณ จากนั้นจัดการบทสนทนา ฝึก AI และอ่านข้อมูลวิเคราะห์ ทั้งหมดนี้ทำได้จากโปรแกรมแก้ไขโค้ดหรือแอปแชทของคุณ เริ่มได้ด้วยคำสั่งเดียว แล้ว claim workspace ในเบราว์เซอร์เพื่อจัดการต่อ

หน้าแลนดิ้ง: **https://mcp.singchat.org**

---

## เริ่มต้นอย่างรวดเร็ว

### Claude Code

```bash
claude mcp add --transport http singchat https://mcp.singchat.org
```

บอกผู้ช่วยของคุณว่า *"ตั้งค่า SingChat ให้เว็บไซต์ของฉัน"* `singchat_setup` จะสร้าง workspace แบบฟรีและส่งคืนสคริปต์ embed ที่พร้อมวาง พร้อมลิงก์ claim ในเบราว์เซอร์ที่มีอายุสั้นและใช้ได้ครั้งเดียว เปิดลิงก์เพื่อตั้งค่าข้อมูลเข้าสู่ระบบของคุณเอง หลัง claim สำเร็จ เบราว์เซอร์จะแสดง MCP key เพียงครั้งเดียว รหัสผ่านและคีย์ระยะยาวจะไม่ถูกส่งกลับให้โมเดลหรือใส่ไว้ใน URL ลิงก์หมดอายุภายใน 15 นาที หลัง claim แล้ว ให้เพิ่ม key นี้ในการตั้งค่า MCP client เป็นส่วนหัว `Authorization: Bearer <MCP key>` และอย่าวางลงในแชท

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

เมื่อเชื่อมต่อด้วย MCP key ของคุณแล้ว ผู้ช่วยของคุณจะใช้เครื่องมือด้านล่างนี้ได้ เครื่องมือทุกตัวทำงานเฉพาะกับ workspace ที่ผูกกับ API key ของคุณเท่านั้น ไม่มีการรับอาร์กิวเมนต์ tenant ใดๆ ทั้งสิ้น

| เครื่องมือ | หน้าที่ |
| --- | --- |
| `singchat_setup` | สร้าง workspace แบบฟรีและคืนค่าสคริปต์ embed พร้อมลิงก์ claim ในเบราว์เซอร์ที่มีอายุสั้นและใช้ได้ครั้งเดียว |
| `get_embed_snippet` | รับโค้ด embed แบบ HTML / React / Next สำหรับ workspace ของคุณ |
| `claim_account` | รับลิงก์ claim ใหม่สำหรับ workspace เดิมที่มี API key แล้วแต่ยังไม่ได้ claim |
| `list_conversations` / `get_conversation` | เรียกดูและอ่านบทสนทนาของผู้เข้าชม |
| `reply_to_conversation` / `resolve_conversation` | ตอบกลับแบบสดและปิดเธรดโดยไม่ต้องออกจากโปรแกรมแก้ไขโค้ดของคุณ |
| `add_knowledge` | รวบรวมข้อมูลจากเว็บไซต์หรือเพิ่มคู่ถามตอบเพื่อฝึก AI (RAG) |
| `list_knowledge` / `search_knowledge` | ตรวจสอบสถานะการฝึกและดึงข้อมูลความรู้ |
| `configure_agent` / `set_keywords` | ปรับแต่งผู้ช่วย AI, โมเดล และพรอมต์ รวมถึงเพิ่มการตอบกลับอัตโนมัติตามคำสำคัญ (เฉพาะแพ็กเกจที่มีฟีเจอร์นี้) |
| `manage_faq` | สร้าง / อัปเดต / ลบรายการ FAQ |
| `get_analytics` | สถิติบทสนทนา, ข้อความ และการแก้ไขปัญหา |
| `search` / `fetch` | เครื่องมือที่เข้ากันได้กับ OpenAI เพื่อให้ URL เดียวกันใช้เป็น ChatGPT connector ได้ |
| `ping` | ตรวจสอบสถานะการทำงาน |

---

## ทำไมต้อง SingChat

- **แพ็กเกจฟรี ไม่ต้องสมัครสมาชิก** เพื่อเริ่มต้น ขั้นตอน `singchat_setup` จะจัดเตรียม workspace จริงให้ทันที
- **ผู้ช่วยสนับสนุน AI** พร้อมการรวบรวมข้อมูลจากเว็บไซต์ + การฝึกด้วยถามตอบ (RAG), กฎคำสำคัญ และการส่งต่อให้เจ้าหน้าที่
- **ฝังลงได้ทุกแพลตฟอร์ม** มีการฝังแบบ WebView เต็มหน้าจอที่วาง SingChat ลงในแอปมือถือหรือเดสก์ท็อปใดก็ได้ (เชื่อมต่อครั้งเดียว แล้วอัปเดตอัตโนมัติ), วิดเจ็ตเว็บที่ใช้สคริปต์แท็กเดียวสำหรับเว็บไซต์ใดก็ได้ พร้อมช่องทาง Telegram
- **50 ภาษา**, การปรับแบรนด์แบบ white-label และแพลตฟอร์มที่โฮสต์ให้ ไม่ต้องโฮสต์เอง

## ลิงก์

- **หน้าแลนดิ้ง:** https://mcp.singchat.org
- **เอกสาร:** https://singchat.org/docs/mcp
- **MCP Registry:** [`org.singchat/singchat`](https://registry.modelcontextprotocol.io/?search=org.singchat)
- **เว็บไซต์:** https://singchat.org

## สัญญาอนุญาต

MIT, ดูที่ [LICENSE](./LICENSE) ที่เก็บโค้ดนี้เก็บ manifest สาธารณะ, ตัวอย่าง และเอกสารสำหรับเซิร์ฟเวอร์ SingChat MCP ที่โฮสต์ให้
