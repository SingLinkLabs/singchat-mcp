[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Français](./README.fr.md) | **Português** | [Español](./README.es.md) | [العربية](./README.ar.md) | [Русский](./README.ru.md) | [ไทย](./README.th.md) | [हिन्दी](./README.hi.md) | [اردو](./README.ur.md)

# SingChat MCP

> Chat ao vivo gratuito + agente de suporte com IA para o seu site. Configure a partir do **Claude Code, Cursor, ChatGPT, Grok ou Gemini**. Sem cadastro.

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-org.singchat%2Fsingchat-6E56CF)](https://registry.modelcontextprotocol.io/?search=org.singchat)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

**Endpoint:** `https://mcp.singchat.org`

O SingChat MCP permite que qualquer assistente de IA compatível com MCP crie um workspace SingChat gratuito, coloque um widget de chat ao vivo no seu site e depois gerencie conversas, treine a IA e leia análises, tudo a partir do seu editor ou aplicativo de chat. Um comando para começar; depois reivindique o workspace no navegador para gerenciá-lo.

Página inicial: **https://mcp.singchat.org**

---

## Início rápido

### Claude Code

```bash
claude mcp add --transport http singchat https://mcp.singchat.org
```

Depois, peça ao seu assistente: *"Configure o SingChat para o meu site."* `singchat_setup` cria um workspace gratuito e retorna um trecho de incorporação pronto para colar e um link de reivindicação de curta duração e uso único para você abrir no navegador. Abra o link para escolher seus próprios dados de acesso; após a reivindicação, o navegador mostra a chave MCP apenas uma vez. Senhas e chaves de longa duração nunca são retornadas ao modelo nem incluídas na URL. O link expira em 15 minutos. Depois da reivindicação, adicione a chave à configuração do seu cliente MCP no cabeçalho `Authorization: Bearer <MCP key>`; não a cole no chat.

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

`grok.com/connectors`, **New Connector**, **Custom**, depois cole a URL acima. O Grok descobre as ferramentas automaticamente.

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

Depois de conectado com a sua chave MCP, o seu assistente passa a ter as ferramentas abaixo. Cada ferramenta atua apenas no workspace vinculado à sua chave de API, nenhum argumento de tenant é aceito.

| Ferramenta | O que faz |
| --- | --- |
| `singchat_setup` | Cria um workspace gratuito e retorna seu trecho de incorporação e um link de reivindicação de curta duração e uso único para você abrir no navegador |
| `get_embed_snippet` | Obtém o código de incorporação HTML / React / Next para o seu workspace |
| `claim_account` | Obtém um novo link de reivindicação para um workspace antigo, ainda não reivindicado, que já tem uma chave de API |
| `list_conversations` / `get_conversation` | Navega e lê as conversas dos visitantes |
| `reply_to_conversation` / `resolve_conversation` | Responde ao vivo e fecha os tópicos sem sair do seu editor |
| `add_knowledge` | Rastreia um site ou adiciona pares de perguntas e respostas para treinar a IA (RAG) |
| `list_knowledge` / `search_knowledge` | Inspeciona o status do treinamento e recupera o conhecimento |
| `configure_agent` / `set_keywords` | Ajusta o agente de IA, o modelo e o prompt; adiciona respostas automáticas por palavra-chave (nos planos que as incluem) |
| `manage_faq` | Cria / atualiza / exclui itens de FAQ |
| `get_analytics` | Estatísticas de conversas, mensagens e resoluções |
| `search` / `fetch` | Ferramentas compatíveis com OpenAI para que a mesma URL funcione como um conector do ChatGPT |
| `ping` | Verificação de integridade |

---

## Por que o SingChat

- **Camada gratuita, sem cadastro** para começar. O fluxo `singchat_setup` provisiona um workspace real instantaneamente.
- **Agente de suporte com IA** com treinamento por rastreamento de site + perguntas e respostas (RAG), regras de palavra-chave e transferência para humano.
- **Incorpore em qualquer plataforma.** Uma incorporação WebView em tela cheia que coloca o SingChat em qualquer aplicativo mobile ou desktop (conecte uma vez, atualiza sozinho), um widget web de uma única tag de script para qualquer site, além de um canal do Telegram.
- **50 idiomas**, marca white-label e uma plataforma hospedada, nada para hospedar por conta própria.

## Links

- **Página inicial:** https://mcp.singchat.org
- **Documentação:** https://singchat.org/docs/mcp
- **MCP Registry:** [`org.singchat/singchat`](https://registry.modelcontextprotocol.io/?search=org.singchat)
- **Site:** https://singchat.org

## Licença

MIT, consulte [LICENSE](./LICENSE). Este repositório contém o manifesto público, os exemplos e a documentação do servidor SingChat MCP hospedado.
