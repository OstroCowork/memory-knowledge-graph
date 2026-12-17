# Memory Knowledge Graph MCP (`memory-knowledge-graph`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version](https://img.shields.io/badge/Version-v1.0.0-brightgreen.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/Type-mcp-7c3aed.svg)](https://marketplace.ostrojs.com/mcp/memory-knowledge-graph)
[![Category](https://img.shields.io/badge/Category-memory-f59e0b.svg)](https://marketplace.ostrojs.com/mcp/memory-knowledge-graph)
[![Marketplace](https://img.shields.io/badge/Marketplace-Ostro%20Cowork-0ea5e9.svg)](https://marketplace.ostrojs.com/mcp/memory-knowledge-graph)
[![Team](https://img.shields.io/badge/Team-%40OstroCowork%2Fmcp-1f2937.svg)](https://github.com/OstroCowork/memory-knowledge-graph)

Persistent entity-relation knowledge graph MCP server for cross-session architectural memory.

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`mcp.json`](./mcp.json) | Canonical MCP server manifest, `stdio` launch configuration, and repository metadata |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history (`1.0.0` baseline) |
| [`README.md`](./README.md) | Package overview and documentation |

---

## Server Configuration

- **Extension Type:** `mcp` (`memory`)
- **Publisher Tier:** `official_optional` · **Audience:** `agent_callable` · **Removable:** `true`
- **Transport:** `stdio`

| Field | Value |
| :--- | :--- |
| **Command** | `npx` |
| **Arguments** | `["-y", "@modelcontextprotocol/server-memory"]` |
| **Required Environment** | None (`requiredEnv: []`) |

---

## Capabilities & Usage

- **Entity-Relation Graph Persistence:** Stores structured entities, observations, and typed relations across sessions so agents retain architectural decisions, module boundaries, and project conventions.
- **Chat Invocation:** Attach explicitly in chat via `@mcp:memory-knowledge-graph` or rely on automatic on-demand MCP discovery.

### Example Prompts
- `@mcp:memory-knowledge-graph Record the OstroJS ServiceProvider bindings for the auth subsystem.`
- `@mcp:memory-knowledge-graph Query stored entities and relations for the plugin sandbox architecture.`

---

## Install & Links

- **Ostro Marketplace:** [https://marketplace.ostrojs.com/mcp/memory-knowledge-graph](https://marketplace.ostrojs.com/mcp/memory-knowledge-graph)
- **Repository:** [https://github.com/OstroCowork/memory-knowledge-graph](https://github.com/OstroCowork/memory-knowledge-graph)
- **Issues:** [https://github.com/OstroCowork/memory-knowledge-graph/issues](https://github.com/OstroCowork/memory-knowledge-graph/issues)

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
