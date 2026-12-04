# Installing Rightmark MCP (AI Agent Guide)

Rightmark provides two official MCP servers. Both can be installed without API keys or raw file uploads.

## Option 1: Hosted Remote MCP Server (Recommended)

Use Streamable HTTP transport against the official Rightmark endpoint:

- **Endpoint URL:** `https://mcp.rightmark.ai/mcp`
- **Transport:** `streamable-http` (or `http`)
- **Authentication:** Optional OAuth 2.1 (public Price Index benchmarks, dataset appraisal, and Hot Data buyer demand tools work immediately without sign-in; OAuth unlocks Scout, owner, and buyer workspace tools).

Add this entry to your MCP client configuration (`.mcp.json`, Cline `cline_mcp_settings.json`, Cursor `.cursor/mcp.json`, or Claude Desktop):

```json
{
  "mcpServers": {
    "rightmark": {
      "type": "streamable-http",
      "url": "https://mcp.rightmark.ai/mcp"
    }
  }
}
```

For clients that use `"transport": "http"` or omit `"type"`, use:

```json
{
  "mcpServers": {
    "rightmark": {
      "url": "https://mcp.rightmark.ai/mcp"
    }
  }
}
```

## Option 2: Local Custody Companion (Stdio via npm)

Inspect local codebases, generate anonymized structural metadata, and verify Repo Check SHA-256 digests completely offline before sharing anything with Rightmark:

```json
{
  "mcpServers": {
    "rightmark-local-custody": {
      "command": "npx",
      "args": ["-y", "@rightmark/local-custody-mcp"]
    }
  }
}
```

## Verify Installation

1. Confirm tools load from `rightmark` (public tools include `get_price_index`, `appraise_dataset`, `list_public_bounties`, `search_data_types`, and `get_deal_tracker`).
2. Optionally test a public read call such as `list_public_bounties` or `get_price_index` -- no credentials or raw dataset files are required.
3. Full interactive documentation, client setup builders, and security architecture: https://rightmark.ai/connect-ai/
