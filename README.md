# Folio

Look up **76.5M+ official legal entities across 24 countries** directly in your AI agent: corporate identity, directors and corporate officers, beneficial owners, group ownership graphs, financial statements, French NAF sector benchmarks, French real estate (DVF + INSEE Filosofi + MAJIC + Géorisques), collective agreements (DILA ACCO), regulatory enforcement (AMF, ACPR, ADLC, CNIL, DGCCRF), and 6-regime sanctions screening — backed by verifiable official publisher provenance.

Published by [Ordalie](https://ordalie.com) at [folio.ordalie.com](https://folio.ordalie.com).

## Remote MCP server (zero login)

Connect directly to the Streamable HTTP endpoint with no API key required:

```text
https://folio.ordalie.com/mcp
```

Anonymous access queries Folio's local official registry index directly. Pass `Authorization: Bearer <FOLIO_API_KEY>` only when you need live upstream register refreshes or extended quotas.

### One-click install

- **Cursor**: [Install Folio in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=folio&config=eyJ1cmwiOiJodHRwczovL2ZvbGlvLm9yZGFsaWUuY29tL21jcCJ9)
- **VS Code**: [Install Folio in VS Code](vscode:mcp/install?%7B%22name%22%3A%22folio%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Ffolio.ordalie.com%2Fmcp%22%7D)
- **Claude Code**:

```bash
claude mcp add --transport http folio https://folio.ordalie.com/mcp
```

Cursor, Codex, Windsurf, Cline, OpenClaw, Orb, and other MCP clients: add a Streamable HTTP server at `https://folio.ordalie.com/mcp`. Full setup snippets are available at [folio.ordalie.com/agents](https://folio.ordalie.com/agents).

## Tools (6 read-only tools)

- `search_entities`: Search companies, French persons, or French properties across 24 countries with deep B2B screening filters (region, multi-department, NAF & NAF exclusions, legal form, turnover/net income/share capital, YoY growth, net margin, workforce, enterprise category, director age, corporate officers, ESS/mission status, public contracts, land ownership, insolvency & BODACC events).
- `get_entity`: Retrieve a canonical entity dossier (identity, financials, directors, beneficial owners, collective agreements, regulatory sanctions, alerts, and official sources) as compact 2–4 KB Markdown or JSON.
- `get_entity_graph`: Trace corporate ownership, control, subsidiaries, and shared-officer links.
- `screen_sanctions`: Screen names against 6 official sanctions regimes (FR DG Trésor, EU, UN, US OFAC, UK FCDO, CH SECO).
- `get_sector_benchmarks`: Fetch French NAF sector P10 to P90 turnover, EBITDA, EBIT, and net margin percentiles across 670 sectors.
- `get_commune_real_estate`: Fetch official French DVF median prices per m² (apartments, houses, commercial premises) and INSEE Filosofi 2023 median income, poverty rate, and affordability ratio for 35,000+ communes.

## Prompts (4 built-in workflows)

- `company_due_diligence`: Structured KYC/KYB brief combining registry, ownership graph, financials, and sanctions.
- `sanctions_screening`: 6-regime sanctions check with identity cross-verification.
- `b2b_market_sourcing`: Multi-criteria B2B company screening and benchmarking workflow.
- `commune_real_estate_brief`: Local French real-estate pricing and socio-economic brief.

## Agent skill

```bash
npx skills add OrdalieTech/folio-mcp
```

The portable skill lives in `skills/folio/SKILL.md`.

## Markdown dossiers & content negotiation

```bash
curl -L -H "Accept: text/markdown" https://folio.ordalie.com/company/FR/775670417
curl -L https://folio.ordalie.com/company/FR/775670417-lvmh-moet-hennessy-louis-vuitton.md
curl -L https://folio.ordalie.com/real-estate/FR/33063-bordeaux.md
```

## Official MCP Registry & Discovery

Listed as `io.github.OrdalieTech/folio` via the GitHub Actions OIDC workflow in this repository.

- Product: https://folio.ordalie.com
- MCP endpoint: https://folio.ordalie.com/mcp
- Agent onboarding: https://folio.ordalie.com/agents
- MCP server card: https://folio.ordalie.com/.well-known/mcp/server-card.json
- Official MCP Registry manifest: https://folio.ordalie.com/.well-known/mcp/server.json
- A2A Agent Card: https://folio.ordalie.com/.well-known/agent-card.json
- OpenAPI 3.1: https://folio.ordalie.com/openapi.json
- llms.txt: https://folio.ordalie.com/llms.txt

- Privacy policy: https://folio.ordalie.com/privacy
- Brand icon: https://folio.ordalie.com/icon-512.png
