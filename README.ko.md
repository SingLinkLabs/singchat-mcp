[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | **한국어** | [Français](./README.fr.md) | [Português](./README.pt.md) | [Español](./README.es.md) | [العربية](./README.ar.md) | [Русский](./README.ru.md) | [ไทย](./README.th.md) | [हिन्दी](./README.hi.md) | [اردو](./README.ur.md)

# SingChat MCP

> 웹사이트를 위한 무료 실시간 채팅 + AI 지원 상담원. **Claude Code, Cursor, ChatGPT, Grok, Gemini**에서 설정하세요. 가입 불필요.

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-org.singchat%2Fsingchat-6E56CF)](https://registry.modelcontextprotocol.io/?search=org.singchat)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

**엔드포인트:** `https://mcp.singchat.org`

SingChat MCP를 사용하면 MCP를 지원하는 모든 AI 어시스턴트가 무료 SingChat 워크스페이스를 만들고, 실시간 채팅 위젯을 웹사이트에 배치한 다음, 대화 관리, AI 학습, 분석 확인까지 전부 에디터나 채팅 앱에서 처리할 수 있습니다. 명령어 하나로, 가입은 필요 없습니다.

랜딩 페이지: **https://mcp.singchat.org**

---

## 스크린샷

[![SingChat live chat widget embedded in a web app dashboard](./assets/singchat-live-chat-widget.png)](https://singchat.org)
*SingChat 실시간 채팅 위젯을 스크립트 태그 한 줄로 실제 제품에 임베드한 모습입니다.*

[![SingChat AI support agent answering a customer question in the chat widget](./assets/singchat-ai-support-agent.png)](https://singchat.org)
*AI 지원 상담원이 고객 질문에 즉시 답하고 필요할 때 사람에게 인계합니다.*

[![SingChat in-widget help center with self-service articles and FAQ](./assets/singchat-help-center-articles.png)](https://singchat.org)
*내장 도움말 센터가 셀프서비스 문서와 FAQ를 위젯 안에 바로 제공합니다.*

[![SingChat knowledge base search inside the chat widget](./assets/singchat-knowledge-base-search.png)](https://singchat.org)
*즉시 지식 베이스 검색으로 방문자가 스스로 답을 찾을 수 있습니다.*

---

## 빠른 시작

### Claude Code

```bash
claude mcp add --transport http singchat https://mcp.singchat.org
```

그런 다음 어시스턴트에게 이렇게 요청하기만 하면 됩니다. *"내 웹사이트에 SingChat을 설정해줘."* 어시스턴트가 `singchat_setup`을 실행하면 무료 워크스페이스가 생성되고, 채팅 안에서 **바로 사용할 수 있는 대시보드 로그인 정보(이메일 + 임시 비밀번호 + 로그인 URL)**, 붙여넣기만 하면 되는 임베드 스니펫, 그리고 API 키를 건네받습니다. 그 정보로 https://singchat.org/login 에서 로그인하면 전체 대시보드에 접근할 수 있고, 그다음 설정에서 이메일과 비밀번호를 변경하면 됩니다. 이 모든 과정을 AI가 처리하며, 가입 양식은 없습니다.

### Cursor

`~/.cursor/mcp.json`에 추가하세요.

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

설정에서 **개발자 모드**를 켠 다음, 위 URL로 원격 MCP 커넥터를 추가하세요. 회사 지식 검색과 심층 리서치를 위한 `search` / `fetch` 커넥터로도 작동합니다.

### Grok (xAI)

`grok.com/connectors`에서 **New Connector**, **Custom**을 선택한 다음 위 URL을 붙여넣으세요. Grok이 도구를 자동으로 검색합니다.

### Gemini (Gemini CLI)

같은 URL을 Gemini CLI의 `settings.json`에 있는 `mcpServers` 블록에 추가하세요.

```json
{
  "mcpServers": {
    "singchat": {
      "url": "https://mcp.singchat.org"
    }
  }
}
```

소비자용 Gemini 앱에는 아직 "MCP 추가" 버튼이 없으므로 Gemini CLI를 사용하세요.

### stdio 전용 클라이언트

```bash
npx mcp-remote https://mcp.singchat.org
```

> **명령줄을 넘어서도 작동합니다.** MCP는 그저 HTTPS 엔드포인트이므로, 클라이언트 앱이 MCP를 지원하는 곳이라면 어디서든 작동합니다. 여기에는 **Claude Desktop (Mac/Windows)**, **ChatGPT 데스크톱**, **claude.ai**, **웹의 ChatGPT**가 포함됩니다. 동일한 URL, `https://mcp.singchat.org`을 사용하세요.

---

## 할 수 있는 일

연결되면 어시스턴트는 17개의 도구를 사용할 수 있습니다. 모든 도구는 당신의 API 키에 연결된 워크스페이스에만 작동하며, 테넌트 인자는 절대 받지 않습니다.

| 도구 | 하는 일 |
| --- | --- |
| `singchat_setup` | 무료 워크스페이스를 만들고 대시보드 로그인 정보(이메일 + 비밀번호), 웹사이트 임베드 스니펫, API 키를 반환합니다(가입 불필요) |
| `get_embed_snippet` | 워크스페이스용 HTML / React / Next 임베드 코드를 가져옵니다 |
| `claim_account` | 에디터에서 생성한 워크스페이스를 인증(claim)할 수 있는 링크를 가져옵니다 |
| `list_conversations` / `get_conversation` | 방문자 대화를 둘러보고 읽습니다 |
| `reply_to_conversation` / `resolve_conversation` | 에디터를 떠나지 않고 실시간으로 답장하고 스레드를 종료합니다 |
| `add_knowledge` | 웹사이트를 크롤링하거나 Q&A 쌍을 추가해 AI를 학습시킵니다(RAG) |
| `list_knowledge` / `search_knowledge` | 학습 상태를 점검하고 지식을 조회합니다 |
| `configure_agent` / `set_keywords` | AI 상담원, 모델, 프롬프트, 키워드 자동 응답을 조정합니다 |
| `manage_faq` | FAQ 항목을 생성 / 수정 / 삭제합니다 |
| `get_analytics` | 대화, 메시지, 해결 통계를 확인합니다 |
| `search` / `fetch` | OpenAI 호환 도구로, 같은 URL이 ChatGPT 커넥터로 작동하게 합니다 |
| `ping` | 상태 점검 |

---

## SingChat을 선택하는 이유

- 시작 시 **무료 등급, 가입 불필요**. `singchat_setup` 흐름이 실제 워크스페이스를 즉시 프로비저닝합니다.
- 웹사이트 크롤링 + Q&A 학습(RAG), 키워드 규칙, 사람 상담원 인계 기능을 갖춘 **AI 지원 상담원**.
- **모든 플랫폼에 임베드.** Web, iOS, Android, React Native, Flutter용 네이티브 SDK, SingChat을 모든 모바일 또는 데스크톱 앱에 넣어주는 전체 화면 WebView 임베드(한 번 연결하면 자동 업데이트됨), 모든 사이트를 위한 스크립트 태그 한 줄짜리 웹 위젯, 그리고 Telegram / WhatsApp 채널까지.
- **13개 언어**, 화이트 라벨 브랜딩, 그리고 호스팅형 플랫폼, 직접 호스팅할 것이 없습니다.

## 링크

- **랜딩:** https://mcp.singchat.org
- **문서:** https://singchat.org/docs/mcp
- **MCP Registry:** [`org.singchat/singchat`](https://registry.modelcontextprotocol.io/?search=org.singchat)
- **웹사이트:** https://singchat.org

## 라이선스

MIT, [LICENSE](./LICENSE)를 참조하세요. 이 저장소에는 호스팅형 SingChat MCP 서버의 공개 매니페스트, 예제, 문서가 담겨 있습니다.
