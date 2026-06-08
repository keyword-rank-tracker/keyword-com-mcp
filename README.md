# Keyword.com MCP Server

> Bring live SEO rank tracking, SERP analytics, AI search visibility, and keyword research straight into Claude, Cursor, and any MCP-compatible AI agent.

[![MCP](https://img.shields.io/badge/Model_Context_Protocol-compatible-7C3AED)](https://modelcontextprotocol.io)
[![Keyword.com](https://img.shields.io/badge/Powered_by-Keyword.com-3B425B)](https://keyword.com)
<!-- TODO: add real badges once published: npm version, license, CI -->

The **Keyword.com MCP** turns your rank-tracking data into something your AI assistant can actually *use*. Ask a question in plain English — "how did my money keywords move this week?", "what's beating me on the SERP for `project management software`?", "where am I being cited in AI Overviews?" — and Claude pulls the real numbers from your Keyword.com account and answers with grounded data.

No CSV exports. No dashboard hopping. No hallucinated search volumes — every metric comes from the live API.

---

## Why connect Keyword.com to your AI agent?

| Without the MCP | With the MCP |
|---|---|
| Export CSVs, paste into a chat, hope the model reads them right | Ask in natural language, get answers from live data |
| Models invent search volumes and CPCs | Real MSV / CPC / competition from the upstream provider |
| Manual weekly reporting | "Write this client's weekly report" → done, grounded in real movement |
| Jump between rank tracker, SERP tools, AI-visibility tools | One conversational surface across all of it |

---

## What it can do

The server exposes the full Keyword.com surface across four areas:

### 📊 Rank tracking & projects
Create and manage projects, add/update/move/delete tracked keywords, pull ranking history, weekly gainers & losers, keyword-level metrics, and tag/group organization. Export any slice to a signed CSV URL.

### 🔍 SERP intelligence
Share of voice, visibility and visibility drivers, ranking distribution trends, top pages, emerging pages, estimated traffic, SERP feature presence, search-intent classification, anomalies, movers windows, and head-to-head competitor comparison.

### 🤖 AI search visibility (AIV)
Track how your brand shows up in AI answers — list AI-visibility domains, pull visibility metrics, citations, sentiment, and the search terms driving AI mentions.

### 💡 Keyword research
Grounded suggestions with **real** search volumes — related keywords from a seed, competitor keyword gaps from a domain, and "what am I missing?" pulled from your connected Google Search Console data.

➡️ **[Full tool reference →](docs/TOOLS.md)**

---

## Install

The Keyword.com MCP is a **hosted connector** — there's nothing to download or run. You connect your AI client to the endpoint and sign in with your Keyword.com account (OAuth); your data stays behind your own login.

**Endpoint:**
```
https://mcp.keyword.com   <!-- TODO: confirm the real connector URL -->
```

### Claude (Desktop & Web)

1. Open **Settings → Connectors → Add custom connector**.
2. Paste the endpoint URL above.
3. Click **Connect** and authorize with your Keyword.com account.

### Claude Code

```bash
claude mcp add --transport http keyword-com https://mcp.keyword.com
```
Then run any Keyword.com prompt — you'll be guided through the OAuth sign-in on first use.

### Cursor / Windsurf / other MCP clients

Add a remote (HTTP/SSE) MCP server pointing at the endpoint above and complete the OAuth flow when prompted.

> **Requires:** a Keyword.com account. No API key to copy-paste — authorization happens through OAuth on connect.

---

## Try it

Once connected, just ask Claude:

> *"List my Keyword.com projects."*

> *"For my main project, what are the top 10 keywords that gained rank this week and what drove it?"*

> *"Build a share-of-voice comparison between me and my top competitor for the last 90 days."*

> *"Find 20 keywords I'm not tracking that I already get GSC impressions for."*

> *"Where is my brand being cited in AI search, and what's the sentiment?"*

➡️ **[More example prompts →](docs/EXAMPLES.md)**

---

## Powers ready-made workflows (Skills)

The MCP is the foundation for several Claude Skills that automate real SEO jobs end-to-end:

- **`/weekly-report`** — client-ready weekly SEO report for any project
- **`/ppc-savings`** — quantify what your organic rankings would cost in Google Ads
- **`/serp-competitor-analysis`** — top-10 SERP teardown with intent, performance & authority gaps
- **`agency-prospecting`** — Apollo + Keyword.com → white-labeled ViewKey report + cold-email draft

<!-- TODO: link these to their public repos / install commands once available -->

---

## How it works

```
You (natural language)
      │
      ▼
Claude / Cursor / MCP client
      │  (Model Context Protocol)
      ▼
keyword-com-mcp  ──HTTPS──▶  Keyword.com API
      │
      ▼
Grounded, real ranking & SERP data back into your chat
```

The model never guesses metrics — search volumes, CPCs, ranks, and SERP features all come from the live API.

---

## Links

- 🌐 [Keyword.com](https://keyword.com)
- 📖 [Model Context Protocol](https://modelcontextprotocol.io)
- 🛠️ [Tool reference](docs/TOOLS.md) · [Examples](docs/EXAMPLES.md)
- 💬 Issues & feature requests → [open an issue](../../issues)

---

<sub>Built with the [Model Context Protocol](https://modelcontextprotocol.io). Keyword.com is a registered trademark of its respective owner.</sub>
