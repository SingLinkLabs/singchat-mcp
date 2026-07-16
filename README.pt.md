[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Français](./README.fr.md) | **Português** | [Español](./README.es.md) | [العربية](./README.ar.md) | [Русский](./README.ru.md) | [ไทย](./README.th.md) | [हिन्दी](./README.hi.md) | [اردو](./README.ur.md)

# SingChat MCP

> Chat ao vivo gratuito + agente de suporte com IA para o seu site. Configure a partir do **Claude Code, Cursor, ChatGPT, Grok ou Gemini**. Sem cadastro.

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-org.singchat%2Fsingchat-6E56CF)](https://registry.modelcontextprotocol.io/?search=org.singchat)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

**Endpoint:** `https://mcp.singchat.org`

O SingChat MCP permite que qualquer assistente de IA compatível com MCP crie um workspace SingChat gratuito, coloque um widget de chat ao vivo no seu site e depois gerencie conversas, treine a IA e leia análises, tudo a partir do seu editor ou aplicativo de chat. Um comando, zero cadastro.

Página inicial: **https://mcp.singchat.org**

---

## Capturas de tela

[![SingChat live chat widget embedded in a web app dashboard](./assets/singchat-live-chat-widget.png)](https://singchat.org)
*O widget de chat ao vivo do SingChat, incorporado em um produto real com uma única tag de script.*

[![SingChat AI support agent answering a customer question in the chat widget](./assets/singchat-ai-support-agent.png)](https://singchat.org)
*O agente de suporte com IA responde às perguntas dos clientes instantaneamente e transfere para um humano quando necessário.*

[![SingChat in-widget help center with self-service articles and FAQ](./assets/singchat-help-center-articles.png)](https://singchat.org)
*Uma central de ajuda integrada coloca artigos de autoatendimento e FAQ dentro do próprio widget.*

[![SingChat knowledge base search inside the chat widget](./assets/singchat-knowledge-base-search.png)](https://singchat.org)
*A busca instantânea na base de conhecimento permite que os visitantes encontrem respostas por conta própria.*

---

## Início rápido

### Claude Code

```bash
claude mcp add --transport http singchat https://mcp.singchat.org
```

Depois, basta pedir ao seu assistente: *"Configure o SingChat para o meu site."* Ele executa `singchat_setup`, que cria um workspace gratuito e lhe entrega, no chat, um **login do painel pronto para uso (e-mail + senha temporária + URL de login)**, um trecho de incorporação pronto para colar e a sua chave de API. Faça login em https://singchat.org/login com esses dados para acessar o painel completo e depois altere o e-mail e a senha em Configurações. Tudo é feito pela IA, sem formulário de cadastro.

### Cursor

Adicione a `~/.cursor/mcp.json`:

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

Nas Configurações, ative o **Modo desenvolvedor** e depois adicione um conector MCP remoto com a URL acima. Ele também funciona como um conector `search` / `fetch` para conhecimento corporativo e pesquisa aprofundada.

### Grok (xAI)

`grok.com/connectors`, **Novo conector**, **Personalizado**, depois cole a URL acima. O Grok descobre as ferramentas automaticamente.

### Gemini (Gemini CLI)

Adicione a mesma URL ao bloco `mcpServers` no `settings.json` do Gemini CLI:

```json
{
  "mcpServers": {
    "singchat": {
      "url": "https://mcp.singchat.org"
    }
  }
}
```

O aplicativo Gemini para consumidores ainda não tem um botão "adicionar MCP", então use o Gemini CLI.

### Qualquer cliente somente stdio

```bash
npx mcp-remote https://mcp.singchat.org
```

> **Funciona além da linha de comando.** O MCP é apenas um endpoint HTTPS, então também funciona onde quer que o aplicativo cliente suporte MCP, incluindo **Claude Desktop (Mac/Windows)**, **ChatGPT desktop**, **claude.ai** e **ChatGPT na web**. Use a mesma URL, `https://mcp.singchat.org`.

---

## O que você pode fazer

Depois de conectado, o seu assistente ganha 17 ferramentas. Cada ferramenta atua apenas no workspace vinculado à sua chave de API, nenhum argumento de tenant é aceito.

| Ferramenta | O que faz |
| --- | --- |
| `singchat_setup` | Cria um workspace gratuito e retorna um login do painel (e-mail + senha), o trecho de incorporação do site e uma chave de API (sem cadastro) |
| `get_embed_snippet` | Obtém o código de incorporação HTML / React / Next para o seu workspace |
| `claim_account` | Obtém um link para reivindicar um workspace criado a partir do seu editor |
| `list_conversations` / `get_conversation` | Navega e lê as conversas dos visitantes |
| `reply_to_conversation` / `resolve_conversation` | Responde ao vivo e fecha os tópicos sem sair do seu editor |
| `add_knowledge` | Rastreia um site ou adiciona pares de perguntas e respostas para treinar a IA (RAG) |
| `list_knowledge` / `search_knowledge` | Inspeciona o status do treinamento e recupera o conhecimento |
| `configure_agent` / `set_keywords` | Ajusta o agente de IA, o modelo, o prompt e as respostas automáticas por palavra-chave |
| `manage_faq` | Cria / atualiza / exclui itens de FAQ |
| `get_analytics` | Estatísticas de conversas, mensagens e resoluções |
| `search` / `fetch` | Ferramentas compatíveis com OpenAI para que a mesma URL funcione como um conector do ChatGPT |
| `ping` | Verificação de integridade |

---

## Por que o SingChat

- **Camada gratuita, sem cadastro** para começar. O fluxo `singchat_setup` provisiona um workspace real instantaneamente.
- **Agente de suporte com IA** com treinamento por rastreamento de site + perguntas e respostas (RAG), regras de palavra-chave e transferência para humano.
- **Incorpore em qualquer plataforma.** SDKs nativos para Web, iOS, Android, React Native e Flutter, uma incorporação WebView em tela cheia que coloca o SingChat em qualquer aplicativo mobile ou desktop (conecte uma vez, atualiza sozinho), um widget web de uma única tag de script para qualquer site, além dos canais Telegram / WhatsApp.
- **13 idiomas**, marca white-label e uma plataforma hospedada, nada para hospedar por conta própria.

## Links

- **Página inicial:** https://mcp.singchat.org
- **Documentação:** https://singchat.org/docs/mcp
- **MCP Registry:** [`org.singchat/singchat`](https://registry.modelcontextprotocol.io/?search=org.singchat)
- **Site:** https://singchat.org

## Licença

MIT, consulte [LICENSE](./LICENSE). Este repositório contém o manifesto público, os exemplos e a documentação do servidor SingChat MCP hospedado.
