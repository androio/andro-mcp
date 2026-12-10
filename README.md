# Andro.io MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-androio-andro-mcp-972c834d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-androio-andro-mcp-972c834d)

<img src="logo.png" alt="Andro.io" width="96" align="right">

A remote [Model Context Protocol](https://modelcontextprotocol.io) server that lets AI assistants **search and analyse the Android (Google Play) app catalog** of [Andro.io](https://andro.io): find apps, read full app details, browse category top charts, and rank developers.

- **Endpoint:** `https://mcp.andro.io/mcp` (Streamable HTTP, stateless, JSON responses)
- **Auth:** none required. Optional `X-API-Key` header raises the limit from 60 to 600 requests/minute per IP. [Request a key](https://andro.io/contact).
- **Read-only:** every tool only reads public catalog data. Nothing is written or changed.
- **Docs:** https://mcp.andro.io/ - REST API at https://api.andro.io/

## Tools

| Tool | What it does |
|---|---|
| `search_apps` | Keyword search by name, developer or purpose (e.g. "vpn", "pdf scanner"). Filter by free/paid, sort, paginate. |
| `get_app` | Full details of one app by Andro.io slug or Google Play package name: description, release notes, screenshots, version, rating, price, developer, category, Play link. |
| `list_categories` | All categories with ids and app counts. |
| `get_category_apps` | Top-ranked apps in a category (US Google Play charts). |
| `get_top_developers` | Developers ranked by the Andro.io Developer Power Index (reach, quality, freshness, portfolio). |
| `get_developer` | Profile of one developer: rank, app count, average rating, most popular apps. |

All tools carry `readOnlyHint: true` annotations and titles.

## Example prompts

- "Find the best free PDF scanner apps for Android and compare their ratings."
- "What are the top apps in the Productivity category right now?"
- "Who are the highest-ranked Android developers, and what are their most popular apps?"
- "Get details for com.whatsapp: latest version, rating and category."

## Connect

**Claude Code**

```bash
claude mcp add --transport http andro https://mcp.andro.io/mcp
```

**Claude.ai / Claude Desktop:** Settings > Connectors > Add custom connector > `https://mcp.andro.io/mcp`

**Cursor / VS Code / other clients** (`mcp.json`):

```json
{
  "mcpServers": {
    "andro": { "url": "https://mcp.andro.io/mcp" }
  }
}
```

With an API key (clients that support headers):

```json
{
  "mcpServers": {
    "andro": {
      "url": "https://mcp.andro.io/mcp",
      "headers": { "X-API-Key": "YOUR_KEY" }
    }
  }
}
```

## Privacy and terms

The server is stateless and keeps no user accounts or sessions. See the [privacy policy](https://andro.io/privacy) and [terms](https://andro.io/terms). Support: https://andro.io/contact

## About this repository

This repository holds the public listing metadata (`server.json`) and documentation for the hosted server. The catalog and server code are not open source. License for the contents of this repo: MIT.
