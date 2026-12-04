# Fynch MCP Server

Connect **Fynch** (`https://mcp.getfynch.com/mcp`) to **Cursor**, **Claude**, **ChatGPT**, **VS Code**, **Gemini CLI**, **Google Antigravity**, and any MCP-compatible client over **Streamable HTTP + OAuth 2.1**.

Give your AI assistant live technical SEO & AI Answer Engine (AEO) audits, framework-ready JSON-LD and `/llms.txt` remediation packages, workspace Brand Voice & ICP guidelines, verified sitemap internal links, anti-slop copy grading, first-party AI crawler analytics, local business visibility diagnostics, and versioned Workspace Notes.

> This repository contains public documentation and MCP metadata for the hosted Fynch MCP server (`https://mcp.getfynch.com/mcp`). No account credentials or proprietary backend code are stored here.

- **Remote MCP URL:** `https://mcp.getfynch.com/mcp`
- **Transport:** Streamable HTTP (`POST /mcp`)
- **Authentication:** OAuth 2.1 + PKCE (S256) + Dynamic Client Registration (RFC 7591), or optional scoped Bearer tokens (`fyn_mcp_...`) for headless CI
- **Setup & Documentation:** https://app.getfynch.com/mcp
- **Official MCP Registry:** `com.getfynch/fynch`
- **Privacy Policy:** https://app.getfynch.com/corp_privacy
- **Terms of Service:** https://app.getfynch.com/corp_terms
- **Support:** help@getfynch.com

---

## Quick Setup

### Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`)

Add Fynch to your Cursor MCP config and click **Connect** to complete OAuth sign-in (works in both Cursor IDE and Cursor Cloud Agents):

```json
{
  "mcpServers": {
    "fynch": {
      "url": "https://mcp.getfynch.com/mcp"
    }
  }
}
```

### Claude (Claude.ai & Claude Code)

- **Claude.ai / Claude Desktop:** Install **Fynch** directly from the **Claude Connectors** directory and sign in via OAuth.
- **Claude Code CLI:**
  ```bash
  claude mcp add --transport http fynch https://mcp.getfynch.com/mcp
  ```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "fynch": {
      "type": "http",
      "url": "https://mcp.getfynch.com/mcp"
    }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/getfynch/fynch-gemini-extension
```

Then run `/mcp auth fynch` inside Gemini CLI.

### Headless CI / Scoped Bearer Token

Generate a workspace-scoped API key (`fyn_mcp_...`, Read-Only or Read & Write) in **Fynch Workspace → Settings → Integrations** and pass it in the `Authorization` header:

```json
{
  "mcpServers": {
    "fynch": {
      "url": "https://mcp.getfynch.com/mcp",
      "headers": {
        "Authorization": "Bearer fyn_mcp_<YOUR_TOKEN>"
      }
    }
  }
}
```

---

## Available Tools (20)

| Category | Tools | What They Do |
|---|---|---|
| **SEO & AI Search (AEO)** | `audit_url_seo_aeo`, `get_seo_aeo_fix_package`, `check_ai_mentions`, `get_keyword_metrics`, `queue_deep_background_audit`, `get_audit_task_status` | Live technical SEO & AI citability scoring (URL or pasted HTML), framework-ready JSON-LD / `/robots.txt` / `/llms.txt` fixes (Next.js, WordPress, Shopify, Webflow, etc.), live AI citation checks, keyword volume/CPC metrics, and multi-page background audits. |
| **Brand Voice & Copy Quality** | `recommend_verified_links`, `grade_draft_slop`, `stress_test_copy`, `generate_grounded_content_ideas` | Ground internal links strictly from your verified sitemap (zero hallucinated URLs), score drafts for AI clichés and Brand Voice alignment, pressure-test hooks with synthetic buyer personas, and generate signal-grounded content pillars. |
| **First-Party & AI Crawler Analytics** | `query_first_party_analytics` | Query up to 90 days of Fynch Pixel traffic, conversions, attribution cohorts (`chatgpt_organic`, `chatgpt_paid`, `paid_ads`, `organic_or_direct`), and AI crawler hits (`GPTBot`, `ClaudeBot`, `PerplexityBot`). |
| **US Local Business Visibility** | `resolve_local_business`, `run_local_rank_audit` | Resolve public US commercial business listings (with or without a website) and benchmark local Top 3 standing, 90-day review velocity, competitor complaints, NAP consistency, and AI local recommendations. |
| **Workspace Notes & Session** | `search_notes`, `list_notes`, `get_note`, `create_note`, `update_note`, `get_current_workspace`, `disconnect_workspace` | Semantic search, read, create, and update versioned workspace notes/briefs/reports, inspect the active workspace connection, and cleanly revoke/switch OAuth workspaces. |

### Built-In Resources & Prompts
- **Resources:** `fynch://context/brand-guidelines`, `fynch://context/business-overview`, `fynch://context/seo-strategy`, and `fynch://notes/{note_id}`
- **Prompts:** `audit-page`, `draft-on-brand`, `ship-seo-fixes`, `pitch-local-client`, `monthly-client-qbr`

---

## Security & Scope Boundaries

- **Single-Workspace Isolation:** Every OAuth session and API key is bound to strictly one Fynch workspace at a time to prevent cross-client data bleed.
- **Least-Privilege Scopes:** Supports `mcp:read_only` (15 diagnostic/analytics/context tools + OAuth disconnect) and `mcp:read_write` (all 20 tools).
- **Safe by Design:** Live website publishing, outbound email sending, and ad-spend controls are **never** exposed over MCP.
- **Free Trial Included:** New users can sign in with Google or a 6-digit email code right inside the OAuth popup to start a free trial workspace (no credit card required).

---

## License

Documentation and metadata in this repository are licensed under the [MIT License](./LICENSE). The hosted Fynch service is governed by the [Fynch Terms of Service](https://app.getfynch.com/corp_terms).
