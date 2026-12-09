# Folio by Ordalie

Look up **80M+ official legal entities across 26 countries** directly in your AI agent: corporate identity, active and former directors, beneficial owners (UBOs), group ownership graphs, financial statements, French NAF sector benchmarks, French real estate (DVF + INSEE Filosofi + MAJIC + Géorisques), collective agreements (DILA ACCO), ESG disclosures (Egapro, ADEME BEGES Scope 1/2/3 & CSRD), regulatory enforcement (AMF, ACPR, ADLC, CNIL, DGCCRF), ICIJ Offshore Leaks cross-references, official PEP registers, and 6-regime sanctions screening, backed by verifiable official publisher provenance.

Published by [Ordalie](https://ordalie.com) at [folio.ordalie.com](https://folio.ordalie.com).

## Remote MCP server (zero login)

Connect directly to the Streamable HTTP endpoint with no API key required:

```text
https://folio.ordalie.com/mcp
```

Anonymous access is read-only and requires no account or API key within reasonable fair-use limits. Pass `Authorization: Bearer <FOLIO_API_KEY>` only when you need extended quotas.

### One-click install

- **Claude**: [Connect Folio by Ordalie in Claude](https://claude.ai/directory/connectors/ordalie-folio) (published in the official Claude Connectors Directory)
- **Cursor**: [Install Folio in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=folio&config=eyJ1cmwiOiJodHRwczovL2ZvbGlvLm9yZGFsaWUuY29tL21jcCJ9)
- **VS Code**: [Install Folio in VS Code](vscode:mcp/install?%7B%22name%22%3A%22folio%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Ffolio.ordalie.com%2Fmcp%22%7D)
- **Claude Code**:

```bash
claude mcp add --transport http folio https://folio.ordalie.com/mcp
```

- **Agent Skills (`skills.sh` / Claude Code / Codex / Cursor / OpenCode)**:

```bash
npx skills add OrdalieTech/folio-mcp
```

Full setup instructions for ChatGPT, Mistral Le Chat, and direct HTTP (`curl` / `fetch`) are available at [folio.ordalie.com/agents](https://folio.ordalie.com/agents).

## Tools (6 read-only tools)

- `search_entities`: Search companies, French persons, or French properties across 26 countries with deep B2B screening filters (region, multi-department, NAF & NAF exclusions, legal form, turnover/net income/share capital, YoY growth, net margin, workforce, enterprise category, director age, corporate officers, ESS/mission status, public contracts, land ownership, insolvency & BODACC events).
- `get_entity`: Retrieve a canonical entity dossier (identity, financials, active & former directors, beneficial owners, ESG/Egapro/BEGES, collective agreements, regulatory sanctions, ICIJ/PEP references, and official sources) as compact 2 to 4 KB Markdown or JSON.
- `get_entity_graph`: Trace corporate ownership, control, subsidiaries, and shared-officer links.
- `screen_sanctions`: Screen names against 6 official sanctions regimes (FR DG Trésor, EU, UN, US OFAC, UK FCDO, CH SECO).
- `get_sector_benchmarks`: Fetch French NAF sector P10 to P90 turnover, EBITDA, EBIT, and net margin percentiles across 670 sectors.
- `get_commune_real_estate`: Fetch official French DVF median prices per m² (apartments, houses, commercial premises) and INSEE Filosofi 2023 median income, poverty rate, and affordability ratio for 35,000+ communes.

## Prompts (4 built-in workflows)

- `company_due_diligence`: Structured KYC/KYB brief combining registry, ownership graph, financials, and sanctions.
- `sanctions_screening`: 6-regime sanctions check with identity cross-verification.
- `b2b_market_sourcing`: Multi-criteria B2B company screening and benchmarking workflow.
- `commune_real_estate_brief`: Local French real-estate pricing and socio-economic brief.

## Agent skills

This repository ships 5 composable agent skills under `skills/`:

- `skills/folio/SKILL.md`: General Folio MCP & direct Markdown usage across 26 countries.
- `skills/folio-due-diligence/SKILL.md`: End-to-end KYB / KYC / M&A corporate due diligence playbook.
- `skills/folio-b2b-screening/SKILL.md`: Multi-criteria French & European B2B target screening.
- `skills/folio-sanctions-pep/SKILL.md`: Sanctions, enforcement, ICIJ Offshore Leaks, and PEP compliance checks.
- `skills/folio-french-real-estate/SKILL.md`: French municipal DVF pricing, Filosofi affordability, and corporate land portfolios.

## Direct Markdown (no MCP required)

Every company, real-estate, and benchmark page also supports zero-auth Markdown via `Accept: text/markdown` or `.md`:

```bash
curl -sL -H "Accept: text/markdown" https://folio.ordalie.com/company/FR/775670417
```

## Official registries & inspector

- **Official MCP Registry**: [`com.ordalie.folio/folio`](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.ordalie.folio) · `io.github.OrdalieTech/folio`
- **Glama MCP Connector** (browse tools, quality score, and test online in [MCP Inspector](https://glama.ai/mcp/inspector)):

[![Folio by Ordalie MCP connector](https://glama.ai/mcp/connectors/io.github.OrdalieTech/folio/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.OrdalieTech/folio)

## Coverage & legal

- **26 countries**: FR, GB, US, DE, BE, CH, ES, LU, NO, FI, IE, EE, LT, RO, SE, DK, CZ, NL, IT, PL, SK, AU, JP, CA, SG, plus global GLEIF LEI and 6 sanctions regimes.
- **Privacy Policy**: [folio.ordalie.com/privacy](https://folio.ordalie.com/privacy)
- **Terms of Service**: [folio.ordalie.com/terms](https://folio.ordalie.com/terms)
- **Documentation**: [folio.ordalie.com/agents](https://folio.ordalie.com/agents)
