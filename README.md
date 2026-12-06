# ВЗапросе MCP — 1C:Enterprise 8.3 Query Linter & Knowledge Server

Free, public, read-only **Streamable HTTP MCP server** for **1C:Enterprise 8.3 (1С:Предприятие 8.3)** developers, powered by [vzaprose.ru](https://vzaprose.ru/).

- **Endpoint:** `https://vzaprose.ru/mcp`
- **Transport:** `streamable-http` (MCP `2025-03-26`, no authentication required)
- **Server Card:** `https://vzaprose.ru/.well-known/mcp/server-card.json`
- **OpenAPI:** `https://vzaprose.ru/.well-known/openapi.json`
- **Agent Manifest:** `https://vzaprose.ru/.well-known/agent.json`
- **LLMs Index:** `https://vzaprose.ru/llms.txt`

---

## Available Tools

| Tool | Description |
| :--- | :--- |
| `lint_1c_query` | Static analysis of any 1C:Enterprise 8.3 query text against 12 1C:ITS optimization standards (`VZ-01`..`VZ-12`): virtual table filters in `ГДЕ`, joins with subqueries, composite type dereferencing, unindexed temp tables, leading `%` in `ПОДОБНО`, `ЛЕВОЕ СОЕДИНЕНИЕ` traps, `ИЛИ` in `ПО`, `ВЫБРАТЬ *`, redundant `РАЗЛИЧНЫЕ`, etc. |
| `search_vzaprose` | Full-text search across 40 interactive 1C 8.3 query problems (УТ 11, БП 3.0, ЗУП 3.1, 20k benchmark), 26 engineering handbook guides, 15 query error references, and 23 query operators on [vzaprose.ru](https://vzaprose.ru/). |

---

## Quick Setup

### Claude Code
```bash
claude mcp add --transport http vzaprose https://vzaprose.ru/mcp
```

### Cursor / Windsurf / Generic MCP Client (`mcp.json`)
```json
{
  "mcpServers": {
    "vzaprose": {
      "url": "https://vzaprose.ru/mcp"
    }
  }
}
```

### Quick Smoke Test (`curl`)
```bash
curl -sS -X POST https://vzaprose.ru/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

---

## About ВЗапросе (`vzaprose.ru`)

[ВЗапросе](https://vzaprose.ru/) is an independent browser-based 1C:Enterprise 8.3 query trainer, online console (with UT 11, BP 3.0, ZUP 3.1 datasets and local `1Cv8.1CD` viewer), 7-tab visual query constructor, A/B SQL profiler, and engineering handbook. Not affiliated with 1C Company.
