# Folio

Look up 35M+ companies from official public registries directly in your AI agent: legal identity, directors and corporate officers, beneficial owners, group ownership graphs, financial filings, sector benchmarks, French real estate, and multi-regime sanctions screening, backed by verifiable official source evidence.

Published by [Ordalie](https://ordalie.com) at [folio.ordalie.com](https://folio.ordalie.com).

## Remote MCP server (zero login)

Connect directly to the Streamable HTTP endpoint with no API key required:

```text
https://folio.ordalie.com/mcp
```

Anonymous access queries Folio's local official registry index directly. Pass `Authorization: Bearer <FOLIO_API_KEY>` only when you need live upstream register refreshes or extended quotas.

### Connect

Claude Code:

```bash
claude mcp add --transport http folio https://folio.ordalie.com/mcp
```

Cursor, Codex, Windsurf, OpenClaw, Orb, and other MCP clients: add a Streamable HTTP server at `https://folio.ordalie.com/mcp`. Full setup snippets are available at [folio.ordalie.com/agents](https://folio.ordalie.com/agents).

## Tools

- `search_entities`: Search companies, French persons, or French properties across official registers with structured filters.
- `get_entity`: Retrieve a company dossier (identity, financials, directors, beneficial owners, alerts, and official sources) as compact Markdown or JSON.
- `get_entity_graph`: Trace corporate ownership, control, subsidiaries, and officer links.
- `screen_sanctions`: Screen names against 6 official sanctions regimes (FR DG Tresor, EU, UN, US OFAC, UK FCDO, CH SECO).
- `get_sector_benchmarks`: Fetch French NAF sector P10 to P90 turnover, EBITDA, EBIT, and net margin percentiles.

## Agent skill

```bash
npx skills add OrdalieTech/folio-mcp
```

The portable skill lives in `skills/folio/SKILL.md`.

## Markdown dossiers

```bash
curl -L -H "Accept: text/markdown" https://folio.ordalie.com/company/FR/775670417-lvmh-moet-hennessy-louis-vuitton
curl -L https://folio.ordalie.com/company/FR/775670417-lvmh-moet-hennessy-louis-vuitton.md
```

## Official MCP Registry

Listed as `io.github.OrdalieTech/folio` via the GitHub Actions OIDC workflow in this repository.

## Links

- Product: https://folio.ordalie.com
- MCP endpoint: https://folio.ordalie.com/mcp
- Agent onboarding: https://folio.ordalie.com/agents
- OpenAPI 3.1: https://folio.ordalie.com/openapi.json
- llms.txt: https://folio.ordalie.com/llms.txt
