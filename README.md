# Rightmark MCP

Official Model Context Protocol (MCP) configuration for **Rightmark**, the private AI training-data licensing platform.

- **Connect Hub & Live Workbench:** https://rightmark.ai/connect-ai/
- **Claude Directory (1-click install):** https://claude.ai/directory/rightmark
- **Remote MCP Endpoint (Streamable HTTP):** `https://mcp.rightmark.ai/mcp`
- **Official MCP Registry (Remote):** `ai.rightmark/mcp`
- **Official MCP Registry (Local Custody):** `ai.rightmark/local-custody`
- **Local Custody Companion (npm):** `npx -y @rightmark/local-custody-mcp`
- **Privacy Policy:** https://rightmark.ai/legal/privacy/
- **Support:** hello@rightmark.ai

## Quick Install

### Claude (1-Click)
Install directly from the Claude Connectors Directory: https://claude.ai/directory/rightmark

### Cursor / Windsurf / Claude Code (`.mcp.json`)
```json
{
  "mcpServers": {
    "rightmark": {
      "url": "https://mcp.rightmark.ai/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)
```json
{
  "servers": {
    "rightmark": {
      "type": "http",
      "url": "https://mcp.rightmark.ai/mcp"
    }
  }
}
```

### Optional Local Custody Companion (Zero Raw Data Egress)
Data owners with private codebases or company archives can inspect Repo Check v2.5.1 and Clean Room v0.2.0 metadata strictly offline over local stdio (0 listening TCP ports, 4-file metadata allowlist, `realpath` root jail):

```bash
npx -y @rightmark/local-custody-mcp
```

## Capabilities

- **6 Public Read-Only Tools (No Sign-In):** `appraise_dataset` across 13 data families (indicative estimate, not an offer), `search`, `fetch`, `get_price_index`, `list_public_bounties`, and `start_onboarding`.
- **Authenticated OAuth 2.1 + PKCE S256 Workflows:** 44 typed tools, 23 `rightmark://` resources, 12 prompts, and 6 zero-wildcard CSP SEP-1865 MCP Apps for Data Owners, AI Buyers, Scouts, and Specialist Workers.
- **Mechanical Security Boundaries:** Zero raw files cross MCP (128 KiB JSON metadata ceiling), unconditional HIPAA/minors refusals (`HTTP 422`), server-side 28 CFR Part 202 screening, and mandatory browser human-in-the-loop (HITL) confirmation with SHA-256 payload digests on `https://rightmark.ai/mcp/approve/` for every binding action.
