[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | **Français** | [Português](./README.pt.md) | [Español](./README.es.md) | [العربية](./README.ar.md) | [Русский](./README.ru.md) | [ไทย](./README.th.md) | [हिन्दी](./README.hi.md) | [اردو](./README.ur.md)

# SingChat MCP

> Chat en direct gratuit + agent de support IA pour votre site web. Configurez-le depuis **Claude Code, Cursor, ChatGPT, Grok ou Gemini**. Sans inscription.

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-org.singchat%2Fsingchat-6E56CF)](https://registry.modelcontextprotocol.io/?search=org.singchat)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

**Endpoint :** `https://mcp.singchat.org`

SingChat MCP permet à tout assistant IA compatible MCP de créer un espace de travail SingChat gratuit, d'ajouter un widget de chat en direct sur votre site web, puis de gérer les conversations, d'entraîner l'IA et de consulter les analyses, le tout depuis votre éditeur ou votre application de chat. Une commande pour commencer, puis revendiquez l'espace de travail dans votre navigateur pour le gérer.

Page d'accueil : **https://mcp.singchat.org**

---

## Démarrage rapide

### Claude Code

```bash
claude mcp add --transport http singchat https://mcp.singchat.org
```

Demandez ensuite à votre assistant : *« Configure SingChat pour mon site web. »* `singchat_setup` crée un espace de travail gratuit et renvoie un extrait d’intégration prêt à coller ainsi qu’un lien de revendication à usage unique et de courte durée, à ouvrir vous-même dans le navigateur. Ouvrez ce lien pour choisir vos propres identifiants ; après la revendication, le navigateur affiche la clé MCP une seule fois. Les mots de passe et clés de longue durée ne sont jamais renvoyés au modèle ni placés dans l’URL. Le lien expire au bout de 15 minutes. Après la revendication, ajoutez la clé à la configuration de votre client MCP dans l'en-tête `Authorization: Bearer <MCP key>` ; ne la collez pas dans le chat.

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

Une fois connecté avec votre clé MCP, votre assistant dispose des outils ci-dessous. Chaque outil agit uniquement sur l'espace de travail lié à votre clé API, aucun argument de locataire n'est jamais accepté.

| Outil | Ce qu'il fait |
| --- | --- |
| `singchat_setup` | Crée un espace de travail gratuit et renvoie son extrait d’intégration ainsi qu’un lien de revendication à usage unique et de courte durée, à ouvrir vous-même dans le navigateur |
| `get_embed_snippet` | Obtient le code d'intégration HTML / React / Next pour votre espace de travail |
| `claim_account` | Obtient un nouveau lien de revendication pour un ancien espace de travail non revendiqué qui possède déjà une clé API |
| `list_conversations` / `get_conversation` | Parcourt et lit les conversations des visiteurs |
| `reply_to_conversation` / `resolve_conversation` | Répond en direct et clôture les fils de discussion sans quitter votre éditeur |
| `add_knowledge` | Explore un site web ou ajoute des paires question/réponse pour entraîner l'IA (RAG) |
| `list_knowledge` / `search_knowledge` | Inspecte le statut de l'entraînement et récupère les connaissances |
| `configure_agent` / `set_keywords` | Ajuste l'agent IA, le modèle et le prompt ; ajoute des réponses automatiques par mots-clés (selon le forfait) |
| `manage_faq` | Crée / met à jour / supprime des éléments de FAQ |
| `get_analytics` | Statistiques de conversations, de messages et de résolutions |
| `search` / `fetch` | Outils compatibles OpenAI pour que la même URL fonctionne comme connecteur ChatGPT |
| `ping` | Vérification de l'état |

---

## Pourquoi SingChat

- **Offre gratuite, sans inscription** pour démarrer. Le flux `singchat_setup` provisionne un véritable espace de travail instantanément.
- **Agent de support IA** avec entraînement par exploration de site web + question/réponse (RAG), règles de mots-clés et transfert vers un humain.
- **Intégration sur n'importe quelle plateforme.** Une intégration WebView plein écran qui ajoute SingChat dans n'importe quelle application mobile ou de bureau (connectez-vous une fois, elle se met à jour automatiquement), un widget web à une seule balise de script pour n'importe quel site, ainsi qu'un canal Telegram.
- **50 langues**, image de marque en marque blanche et une plateforme hébergée, rien à héberger soi-même.

## Liens

- **Page d'accueil :** https://mcp.singchat.org
- **Documentation :** https://singchat.org/docs/mcp
- **MCP Registry :** [`org.singchat/singchat`](https://registry.modelcontextprotocol.io/?search=org.singchat)
- **Site web :** https://singchat.org

## Licence

MIT, voir [LICENSE](./LICENSE). Ce dépôt contient le manifeste public, les exemples et la documentation du serveur SingChat MCP hébergé.
