# Folio by Ordalie

Look up **80M+ official legal entities across 28 national registries (24 instant-search + 4 on-demand) and global GLEIF LEI (200+ countries)** directly in your AI agent: unified canonical corporate identity, active and former directors, beneficial owners (UBOs), sourced control chains and ownership graphs, financial statements, US SEC EDGAR daily material filings & Form D / IAPD, EU ESMA financial licenses & sanctions (30 EEA countries), US FDA enforcement recalls, EU TED & FR BOAMP/DECP public procurement, French NAF sector benchmarks, French real estate (DVF + INSEE Filosofi + MAJIC + copropriétés + Géorisques), 203k FR/EP patents, indexed RNE corporate filings, collective agreements (DILA ACCO), ESG disclosures (Egapro, ADEME BEGES Scope 1/2/3 & CSRD), French regulatory enforcement (AMF, ACPR, ADLC, CNIL, DGCCRF), ICIJ Offshore Leaks cross-references, official multi-country PEP registers, and **8-regime sanctions & cross-debarment screening** (including Canada SEMA and World Bank Cross-Debarment), backed by verifiable official publisher provenance.

Published by [Ordalie](https://ordalie.com) at [folio.ordalie.com](https://folio.ordalie.com).

## Remote MCP server (zero login)

Connect directly to the Streamable HTTP endpoint with no API key required:

```text
https://folio.ordalie.com/mcp
```

Anonymous access is read-only and requires no account or API key within reasonable fair-use limits. Pass `Authorization: Bearer <FOLIO_API_KEY>` only when you need extended quotas.

### One-click install

- **Claude**: [Connect Folio by Ordalie in Claude](https://claude.ai/directory/connectors/ordalie-folio) (published in the official Claude Connectors Directory)
- **ChatGPT**: [Install Folio by Ordalie in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b14ffd47b448191aaff6ed52bbf6eaa) (published in the official OpenAI ChatGPT Directory)
- **Cursor**: [Install Folio in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=folio&config=eyJ1cmwiOiJodHRwczovL2ZvbGlvLm9yZGFsaWUuY29tL21jcCJ9)
- **VS Code**: [Install Folio in VS Code](vscode:mcp/install?%7B%22name%22%3A%22folio%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Ffolio.ordalie.com%2Fmcp%22%7D)
- **Claude Code**:

```bash
claude mcp add --transport http folio https://folio.ordalie.com/mcp
```

- **Agent Skills**: Browse and install all 5 skills via [skills.sh/OrdalieTech/folio-mcp](https://skills.sh/OrdalieTech/folio-mcp) (compatible with Claude Code, Codex, Cursor, and OpenCode).

Full setup instructions for ChatGPT, Mistral Le Chat, and direct HTTP access are available at [folio.ordalie.com/agents](https://folio.ordalie.com/agents) and [folio.ordalie.com/llms.txt](https://folio.ordalie.com/llms.txt).

## Tools (5 orthogonal read-only tools)

1. **`search`**: Unified search across `kind="company" | "person" | "property" | "document"`:
   - Companies across 28 national registries (24 instant-search: AU, BE, BR, CA, CH, CZ, DE, EE, ES, FI, FR, GB, IE, IL, JP, LT, LU, LV, NO, PL, RO, SE, SG, US; plus 4 on-demand: DK, IT, NL, SK) and global GLEIF LEI, with deep B2B screening filters (region, multi-department, NAF & NAF exclusions, legal form, turnover/net income/share capital, YoY growth, net margin, workforce, enterprise category, director age, corporate officers, ESS/mission status, public contracts, land ownership, insolvency & BODACC events).
   - French property rights & copropriétés screening (`kind="property"`, `property_kind="all|ownership|copropriete"`, `department`, `commune`, `siren`, `min_lots`).
   - Full-text search over indexed RNE corporate filings and co-mentions (`kind="document"`, `q` or `mentions_for`).
2. **`get_entity`**: Retrieve a canonical entity dossier (`country_code`, `id`, `kind`, `records` across 32 record types, `records_limit`, compact Markdown default or JSON) **or** compare 2–10 entities side by side via `entities[]`.
3. **`get_graph`**: Traverse a French relational network (`mode="network"`) **or** follow a company's sourced multi-hop control chain with cycle detection and distinct `auditor` / `shareholder` / `control` edges (`mode="control_chain"`).
4. **`screen`**: Screen a name (`q`) against 8 official sanctions & cross-debarment regimes, PEPs, and debarment lists **or** prioritize a multi-country portfolio of 1–25 entities in one call (`entities[]`).
5. **`get_market`**: Fetch French NAF sector P10–P90 financial benchmarks (`kind="sector"`, `activity_code`, `year`, `revenue_band`) **or** French DGFiP DVF median prices per m² and INSEE Filosofi income indicators by commune (`kind="real_estate"`, `commune_code` / `commune_name`).

*(Legacy tool names `search_entities`, `get_entity_graph`, `screen_sanctions`, `get_sector_benchmarks`, and `get_commune_real_estate` remain supported server-side as silent aliases for backwards compatibility.)*

## Prompts (4 built-in workflows)

- `company_due_diligence`: Structured KYC/KYB brief combining registry, ownership graph, financials, and sanctions.
- `sanctions_screening`: 8-regime sanctions & cross-debarment check with identity cross-verification.
- `b2b_market_sourcing`: Multi-criteria B2B company screening and benchmarking workflow.
- `commune_real_estate_brief`: Local French real-estate pricing and socio-economic brief.

## Agent skills

This repository ships 5 composable agent skills under `skills/`:

- `skills/folio/SKILL.md`: General Folio MCP (5 tools) & direct Markdown usage across 28 national registries + GLEIF LEI.
- `skills/folio-due-diligence/SKILL.md`: End-to-end KYB / KYC / M&A corporate due diligence playbook.
- `skills/folio-b2b-screening/SKILL.md`: Multi-criteria French & European B2B target screening and side-by-side comparison.
- `skills/folio-sanctions-pep/SKILL.md`: Single-name and portfolio sanctions, enforcement, ICIJ Offshore Leaks, and PEP compliance checks.
- `skills/folio-french-real-estate/SKILL.md`: French municipal DVF pricing, Filosofi affordability, copropriété screening, and corporate land portfolios.

## Direct Markdown & HTTP API

Every company, real-estate, and benchmark page supports zero-auth Markdown via `Accept: text/markdown` or the `.md` suffix:

```http
GET https://folio.ordalie.com/company/FR/775670417
Accept: text/markdown
```

For programmatic exports and monitoring (with an `api-key` header):
- `GET /v1/search` (`company`, `person`, `property`, `document`, plus `format=csv|xlsx` up to 1,000 rows)
- `GET /v1/entity` (`format=csv|xlsx` for annual accounts) and `POST /v1/entity` (batch resolution 1–100)
- `GET /v1/events` (`entities` or `watchlist_id`), `/v1/watchlists`, and `/v1/webhooks`

## Official registries & inspector

- **Official MCP Registry**: [`com.ordalie.folio/folio`](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.ordalie.folio) · `io.github.OrdalieTech/folio`
- **Glama MCP Connector** (browse tools, quality score, and test online in [MCP Inspector](https://glama.ai/mcp/inspector)):

[![Folio by Ordalie MCP connector](https://glama.ai/mcp/connectors/com.ordalie.folio/folio/badges/score.svg)](https://glama.ai/mcp/connectors/com.ordalie.folio/folio)

## Coverage & legal

- **28 national registries + global GLEIF LEI**: AU, BE, BR, CA, CH, CZ, DE, DK, EE, ES, FI, FR, GB, IE, IL, IT, JP, LT, LU, LV, NL, NO, PL, RO, SE, SG, SK, US, plus global GLEIF LEI (200+ countries) and 8 sanctions & cross-debarment regimes.
- **Privacy Policy**: [folio.ordalie.com/privacy](https://folio.ordalie.com/privacy)
- **Terms of Service**: [folio.ordalie.com/terms](https://folio.ordalie.com/terms)
- **Documentation**: [folio.ordalie.com/agents](https://folio.ordalie.com/agents)
