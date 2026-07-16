[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | **Français** | [Português](./README.pt.md) | [Español](./README.es.md) | [العربية](./README.ar.md) | [Русский](./README.ru.md) | [ไทย](./README.th.md) | [हिन्दी](./README.hi.md) | [اردو](./README.ur.md)

# SingChat MCP

> Chat en direct gratuit + agent de support IA pour votre site web. Configurez-le depuis **Claude Code, Cursor, ChatGPT, Grok ou Gemini**. Sans inscription.

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-org.singchat%2Fsingchat-6E56CF)](https://registry.modelcontextprotocol.io/?search=org.singchat)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

**Endpoint :** `https://mcp.singchat.org`

SingChat MCP permet à tout assistant IA compatible MCP de créer un espace de travail SingChat gratuit, d'ajouter un widget de chat en direct sur votre site web, puis de gérer les conversations, d'entraîner l'IA et de consulter les analyses, le tout depuis votre éditeur ou votre application de chat. Une commande, zéro inscription.

Page d'accueil : **https://mcp.singchat.org**

---

## Captures d'écran

[![SingChat live chat widget embedded in a web app dashboard](./assets/singchat-live-chat-widget.png)](https://singchat.org)
*Le widget de chat en direct SingChat, intégré dans un vrai produit avec une seule balise de script.*

[![SingChat AI support agent answering a customer question in the chat widget](./assets/singchat-ai-support-agent.png)](https://singchat.org)
*L'agent de support IA répond instantanément aux questions des clients et transfère à un humain si nécessaire.*

[![SingChat in-widget help center with self-service articles and FAQ](./assets/singchat-help-center-articles.png)](https://singchat.org)
*Un centre d'aide intégré place les articles en libre-service et la FAQ directement dans le widget.*

[![SingChat knowledge base search inside the chat widget](./assets/singchat-knowledge-base-search.png)](https://singchat.org)
*La recherche instantanée dans la base de connaissances permet aux visiteurs de trouver eux-mêmes les réponses.*

---

## Démarrage rapide

### Claude Code

```bash
claude mcp add --transport http singchat https://mcp.singchat.org
```

Ensuite, il vous suffit de demander à votre assistant : *« Configure SingChat pour mon site web. »* Il exécute `singchat_setup`, qui crée un espace de travail gratuit et vous remet, dans le chat, un **identifiant de connexion au tableau de bord prêt à l'emploi (e-mail + mot de passe temporaire + URL de connexion)**, un extrait d'intégration prêt à coller, ainsi que votre clé API. Connectez-vous sur https://singchat.org/login avec ces informations pour accéder au tableau de bord complet, puis changez l'e-mail et le mot de passe dans les Paramètres. Tout est fait par l'IA, sans formulaire d'inscription.

### Cursor

Ajoutez à `~/.cursor/mcp.json` :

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

Dans les Paramètres, activez le **mode Développeur**, puis ajoutez un connecteur MCP distant avec l'URL ci-dessus. Il fonctionne aussi comme connecteur `search` / `fetch` pour la base de connaissances de l'entreprise et la recherche approfondie.

### Grok (xAI)

`grok.com/connectors`, **New Connector**, **Custom**, puis collez l'URL ci-dessus. Grok découvre les outils automatiquement.

### Gemini (Gemini CLI)

Ajoutez la même URL au bloc `mcpServers` du fichier `settings.json` de Gemini CLI :

```json
{
  "mcpServers": {
    "singchat": {
      "url": "https://mcp.singchat.org"
    }
  }
}
```

L'application grand public Gemini n'a pas encore de bouton « ajouter un MCP », utilisez donc Gemini CLI.

### Tout client stdio uniquement

```bash
npx mcp-remote https://mcp.singchat.org
```

> **Fonctionne au-delà de la ligne de commande.** MCP n'est qu'un endpoint HTTPS, il fonctionne donc partout où l'application cliente prend en charge MCP, y compris **Claude Desktop (Mac/Windows)**, **ChatGPT desktop**, **claude.ai** et **ChatGPT sur le web**. Utilisez la même URL, `https://mcp.singchat.org`.

---

## Ce que vous pouvez faire

Une fois connecté, votre assistant obtient 17 outils. Chaque outil agit uniquement sur l'espace de travail lié à votre clé API, aucun argument de locataire n'est jamais accepté.

| Outil | Ce qu'il fait |
| --- | --- |
| `singchat_setup` | Crée un espace de travail gratuit et renvoie un identifiant de connexion au tableau de bord (e-mail + mot de passe), l'extrait d'intégration du site web et une clé API (sans inscription) |
| `get_embed_snippet` | Obtient le code d'intégration HTML / React / Next pour votre espace de travail |
| `claim_account` | Obtient un lien pour revendiquer un espace de travail créé depuis votre éditeur |
| `list_conversations` / `get_conversation` | Parcourt et lit les conversations des visiteurs |
| `reply_to_conversation` / `resolve_conversation` | Répond en direct et clôture les fils de discussion sans quitter votre éditeur |
| `add_knowledge` | Explore un site web ou ajoute des paires question/réponse pour entraîner l'IA (RAG) |
| `list_knowledge` / `search_knowledge` | Inspecte le statut de l'entraînement et récupère les connaissances |
| `configure_agent` / `set_keywords` | Ajuste l'agent IA, le modèle, le prompt et les réponses automatiques par mots-clés |
| `manage_faq` | Crée / met à jour / supprime des éléments de FAQ |
| `get_analytics` | Statistiques de conversations, de messages et de résolutions |
| `search` / `fetch` | Outils compatibles OpenAI pour que la même URL fonctionne comme connecteur ChatGPT |
| `ping` | Vérification de l'état |

---

## Pourquoi SingChat

- **Offre gratuite, sans inscription** pour démarrer. Le flux `singchat_setup` provisionne un véritable espace de travail instantanément.
- **Agent de support IA** avec entraînement par exploration de site web + question/réponse (RAG), règles de mots-clés et transfert vers un humain.
- **Intégration sur n'importe quelle plateforme.** SDK natifs pour Web, iOS, Android, React Native et Flutter, une intégration WebView plein écran qui ajoute SingChat dans n'importe quelle application mobile ou de bureau (connectez-vous une fois, elle se met à jour automatiquement), un widget web à une seule balise de script pour n'importe quel site, ainsi que les canaux Telegram / WhatsApp.
- **13 langues**, image de marque en marque blanche et une plateforme hébergée, rien à héberger soi-même.

## Liens

- **Page d'accueil :** https://mcp.singchat.org
- **Documentation :** https://singchat.org/docs/mcp
- **MCP Registry :** [`org.singchat/singchat`](https://registry.modelcontextprotocol.io/?search=org.singchat)
- **Site web :** https://singchat.org

## Licence

MIT, voir [LICENSE](./LICENSE). Ce dépôt contient le manifeste public, les exemples et la documentation du serveur SingChat MCP hébergé.
