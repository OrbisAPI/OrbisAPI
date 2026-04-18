# Orbis — The API Marketplace for the Agent Era

> 1,000+ APIs. $0.01/call. No signup. Pay with USDC on Base via [x402](https://x402.org).

**[orbisapi.com](https://orbisapi.com)** | [Marketplace](https://orbisapi.com/marketplace) | [For AI Agents](https://orbisapi.com/foragents) | [x402 Protocol](https://orbisapi.com/x402)

---

## What is Orbis?

Orbis is an API marketplace built for the agent era. Instead of API keys, rate limits, and billing dashboards, agents pay per call in USDC using the [x402 protocol](https://x402.org) — a new HTTP payment standard built on Base.

- **No signup required** — agents authenticate with a wallet, not an account
- **$0.01/call** — true micropayments, settled on Base
- **1,000+ APIs** — data, AI, finance, utilities, and more
- **MCP-native** — plug directly into Claude, Cursor, and any MCP-compatible agent

---

## For Developers & Agents

### Use the MCP Server
Give your Claude or Cursor agent access to every API on Orbis:

```json
{
  "mcpServers": {
    "orbis": {
      "command": "npx",
      "args": ["-y", "@orbisapi/mcp"]
    }
  }
}
```

→ [orbis-mcp on npm](https://www.npmjs.com/package/@orbisapi/mcp) | [orbis-mcp on MCP Registry](https://registry.modelcontextprotocol.io/servers/io.github.OrbisAPI/orbis-mcp)

### Call APIs directly with x402
```bash
# Any HTTP client that supports x402 payment headers
curl -H "X-PAYMENT: ..." https://orbisapi.com/api/v1/your-endpoint
```

---

## Key Repos

| Repo | Description |
|------|-------------|
| [orbis-mcp](https://github.com/OrbisAPI/orbis-mcp) | MCP server — plug Orbis into Claude & Cursor |

---

## Links

[![Website](https://img.shields.io/badge/orbisapi.com-000000?style=flat&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjQiIGhlaWdodD0iMjQiIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iMTAiIHN0cm9rZT0id2hpdGUiIHN0cm9rZS13aWR0aD0iMiIgZmlsbD0ibm9uZSIvPjxwYXRoIGQ9Ik0yIDEyaDIwTTEyIDJhMTUuMyAxNS4zIDAgMCAxIDAgMjBNMTIgMmExNS4zIDE1LjMgMCAwIDAgMCAyMCIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBmaWxsPSJub25lIi8+PC9zdmc+)](https://orbisapi.com)
[![X](https://img.shields.io/badge/@OrbisAPI-000000?style=flat&logo=x)](https://x.com/OrbisAPI)
[![npm](https://img.shields.io/npm/v/@orbisapi/mcp?label=%40orbisapi%2Fmcp&color=000000)](https://www.npmjs.com/package/@orbisapi/mcp)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-listed-000000?style=flat)](https://registry.modelcontextprotocol.io/servers/io.github.OrbisAPI/orbis-mcp)
