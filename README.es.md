[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Français](./README.fr.md) | [Português](./README.pt.md) | **Español** | [العربية](./README.ar.md) | [Русский](./README.ru.md) | [ไทย](./README.th.md) | [हिन्दी](./README.hi.md) | [اردو](./README.ur.md)

# SingChat MCP

> Chat en vivo gratuito y agente de soporte con IA para tu sitio web. Configúralo desde **Claude Code, Cursor, ChatGPT, Grok o Gemini**. Sin registro.

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-org.singchat%2Fsingchat-6E56CF)](https://registry.modelcontextprotocol.io/?search=org.singchat)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

**Endpoint:** `https://mcp.singchat.org`

SingChat MCP permite que cualquier asistente de IA compatible con MCP cree un espacio de trabajo gratuito de SingChat, coloque un widget de chat en vivo en tu sitio web y luego gestione conversaciones, entrene la IA y consulte analíticas, todo desde tu editor o aplicación de chat. Un comando para empezar; luego reclama el espacio de trabajo en tu navegador para gestionarlo.

Página de inicio: **https://mcp.singchat.org**

---

## Inicio rápido

### Claude Code

```bash
claude mcp add --transport http singchat https://mcp.singchat.org
```

Luego pídele a tu asistente: *"Configura SingChat para mi sitio web."* `singchat_setup` crea un espacio de trabajo gratuito y devuelve un fragmento de inserción listo para pegar junto con un enlace de reclamación de un solo uso y corta duración que debes abrir tú en el navegador. Abre el enlace para elegir tus propios datos de acceso; al finalizar, el navegador muestra la clave MCP una sola vez. Las contraseñas y claves de larga duración nunca se devuelven al modelo ni se incluyen en la URL. El enlace caduca a los 15 minutos. Después de reclamarlo, añade la clave a la configuración de tu cliente MCP en el encabezado `Authorization: Bearer <MCP key>`; no la pegues en el chat.

### Cursor

Añade a `~/.cursor/mcp.json`:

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

En Configuración, activa el **modo Desarrollador** y luego añade un conector MCP remoto con la URL de arriba. También funciona como conector `search` / `fetch` para el conocimiento de la empresa y la investigación profunda.

### Grok (xAI)

`grok.com/connectors`, **New Connector**, **Custom**, luego pega la URL de arriba. Grok descubre las herramientas automáticamente.

### Gemini (Gemini CLI)

Añade la misma URL al bloque `mcpServers` en el `settings.json` de Gemini CLI:

```json
{
  "mcpServers": {
    "singchat": {
      "url": "https://mcp.singchat.org"
    }
  }
}
```

La app de consumo de Gemini aún no tiene un botón para "añadir MCP", así que usa Gemini CLI.

### Cualquier cliente solo stdio

```bash
npx mcp-remote https://mcp.singchat.org
```

> **Funciona más allá de la línea de comandos.** MCP es simplemente un endpoint HTTPS, así que también funciona dondequiera que la aplicación cliente sea compatible con MCP, incluyendo **Claude Desktop (Mac/Windows)**, **ChatGPT desktop**, **claude.ai** y **ChatGPT en la web**. Usa la misma URL, `https://mcp.singchat.org`.

---

## Qué puedes hacer

Una vez conectado con tu clave MCP, tu asistente dispone de las herramientas siguientes. Cada herramienta actúa solo sobre el espacio de trabajo vinculado a tu clave de API, nunca se acepta ningún argumento de tenant.

| Herramienta | Qué hace |
| --- | --- |
| `singchat_setup` | Crea un espacio de trabajo gratuito y devuelve su fragmento de inserción y un enlace de reclamación de un solo uso y corta duración que debes abrir tú en el navegador |
| `get_embed_snippet` | Obtén el código de inserción HTML / React / Next para tu espacio de trabajo |
| `claim_account` | Obtén un nuevo enlace de reclamación para un espacio de trabajo antiguo sin reclamar que ya tiene una clave de API |
| `list_conversations` / `get_conversation` | Explora y lee las conversaciones de los visitantes |
| `reply_to_conversation` / `resolve_conversation` | Responde en vivo y cierra hilos sin salir de tu editor |
| `add_knowledge` | Rastrea un sitio web o añade pares de preguntas y respuestas para entrenar la IA (RAG) |
| `list_knowledge` / `search_knowledge` | Inspecciona el estado del entrenamiento y recupera el conocimiento |
| `configure_agent` / `set_keywords` | Ajusta el agente de IA, el modelo y el prompt; añade respuestas automáticas por palabra clave (en los planes que las incluyen) |
| `manage_faq` | Crea / actualiza / elimina elementos de FAQ |
| `get_analytics` | Estadísticas de conversaciones, mensajes y resoluciones |
| `search` / `fetch` | Herramientas compatibles con OpenAI para que la misma URL funcione como conector de ChatGPT |
| `ping` | Comprobación de estado |

---

## Por qué SingChat

- **Plan gratuito, sin registro** para empezar. El flujo de `singchat_setup` aprovisiona un espacio de trabajo real al instante.
- **Agente de soporte con IA** con entrenamiento por rastreo de sitios web y preguntas y respuestas (RAG), reglas de palabras clave y transferencia a un humano.
- **Insértalo en cualquier plataforma.** Una inserción WebView a pantalla completa que coloca SingChat en cualquier aplicación móvil o de escritorio (conéctate una vez y se actualiza automáticamente), un widget web de una sola etiqueta de script para cualquier sitio, además de un canal de Telegram.
- **50 idiomas**, marca blanca y una plataforma alojada, nada que autoalojar.

## Enlaces

- **Página de inicio:** https://mcp.singchat.org
- **Documentación:** https://singchat.org/docs/mcp
- **MCP Registry:** [`org.singchat/singchat`](https://registry.modelcontextprotocol.io/?search=org.singchat)
- **Sitio web:** https://singchat.org

## Licencia

MIT, consulta [LICENSE](./LICENSE). Este repositorio contiene el manifiesto público, los ejemplos y la documentación del servidor MCP alojado de SingChat.
