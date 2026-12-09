# Installing Folio MCP Server (Remote Streamable HTTP)

Folio is a hosted, zero-authentication remote MCP server over Streamable HTTP. No local installation, Docker container, or API key is required.

## Endpoint

- URL: `https://folio.ordalie.com/mcp`
- Transport: `streamableHttp` / `http` (Streamable HTTP, JSON-RPC 2.0)
- Authentication: None required for read-only fair-use access (optional `Authorization: Bearer <FOLIO_API_KEY>` for higher quotas)

## Configuration (Cline / Claude Desktop / Cursor / VS Code / Generic MCP Client)

Add the following entry to your MCP settings JSON (`cline_mcp_settings.json`, `.mcp.json`, or `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "folio": {
      "type": "streamableHttp",
      "url": "https://folio.ordalie.com/mcp",
      "disabled": false,
      "autoApprove": [
        "search_entities",
        "get_entity",
        "get_entity_graph",
        "screen_sanctions",
        "get_sector_benchmarks",
        "get_commune_real_estate"
      ]
    }
  }
}
```

## Verification

After adding the server, verify connectivity by calling `tools/list` (expect 6 read-only tools) or invoking:

```json
{
  "tool": "get_entity",
  "arguments": {
    "country_code": "FR",
    "id": "775670417"
  }
}
```

You should receive a structured Markdown dossier for **LVMH MOET HENNESSY LOUIS VUITTON**.
