---
name: folio
description: Query 76.5M+ official companies across 24 countries, directors, ownership graphs, 6 sanctions regimes, financial benchmarks, and French real estate (DVF + Filosofi) using Folio by Ordalie (zero-auth Remote MCP and Markdown dossiers).
---

# Folio Legal-Entity Intelligence

Use Folio (`https://folio.ordalie.com`) to run corporate due diligence, B2B market screening, ownership graph tracing, sanctions screening, financial benchmarking, and French real-estate analysis directly from official registers.

## Setup (Zero-Auth Remote MCP)

Connect any MCP-compatible agent (Claude Code, Cursor, VS Code, Codex, Windsurf, Cline, OpenClaw, Orb):

```bash
claude mcp add --transport http folio https://folio.ordalie.com/mcp
```

Or add to `mcp.json`:

```json
{
  "mcpServers": {
    "folio": {
      "url": "https://folio.ordalie.com/mcp"
    }
  }
}
```

No API key is required for local-register lookups. Pass `Authorization: Bearer <FOLIO_API_KEY>` if you need live upstream register refresh or higher quotas.

## Direct Markdown Dossiers (No MCP Required)

Fetch any company or French commune directly as compact 2–4 KB Markdown:

```bash
curl -L -H "Accept: text/markdown" https://folio.ordalie.com/company/FR/775670417
curl -L https://folio.ordalie.com/company/FR/775670417-lvmh-moet-hennessy-louis-vuitton.md
curl -L https://folio.ordalie.com/real-estate/FR/33063-bordeaux.md
```

## Available MCP Tools (6 tools)

1. `search_entities`: Search companies, French persons, or French properties across 24 countries with deep B2B screening filters (`country_code`, `region`, `department`, `postal_code`, `activity_code`, `exclude_activity_code`, `legal_form_code`, `status`, `turnover_min/max`, `net_income_min/max`, `share_capital_min/max`, `turnover_growth_min/max`, `net_margin_min/max`, `enterprise_category`, `workforce_min`, `is_ess`, `is_mission`, `officer_age_min/max`, `has_corporate_officer`, `has`, `bodacc_event`).
2. `get_entity`: Retrieve a canonical entity dossier (`format: "markdown"` by default for low token usage, or `"json"`). Supports `records` and `records_limit`.
3. `get_entity_graph`: Explore 1-hop relationships (directors, beneficial owners, parent companies, subsidiaries).
4. `screen_sanctions`: Screen any company or person name against 6 official sanctions regimes (FR DG Trésor, EU, UN, US OFAC SDN, UK FCDO, CH SECO).
5. `get_sector_benchmarks`: Fetch French NAF/APE financial benchmark cohorts (P10 to P90 turnover, EBITDA, EBIT, net margin, equity ratios across 670 sectors).
6. `get_commune_real_estate`: Fetch French DVF median prices per m² (apartments, houses, commercial premises) and INSEE Filosofi 2023 median income, poverty rate, and 50 m² affordability ratio across 35,000+ communes.

## Built-In MCP Prompts

- `company_due_diligence`
- `sanctions_screening`
- `b2b_market_sourcing`
- `commune_real_estate_brief`

## Core Workflows

### 1. KYB and Corporate Due Diligence
1. Call `search_entities` with the company name and ISO-2 `country_code` (e.g. `FR`, `GB`, `US`, `DE`, `JP`, `AU`, `NO`, `FI`, `IE`, `BE`, `CA`, `SG`) to resolve the canonical national identifier.
2. Call `get_entity` with `format: "markdown"` to inspect identity, insolvency & PSE restructuring alerts, financials, officers, collective agreements (ACCO), regulatory sanctions (AMF/ACPR/ADLC/CNIL/DGCCRF), and official sources.
3. Call `screen_sanctions` on the company name and key directors.
4. For French companies, call `get_sector_benchmarks` with the company's NAF code to compare margins and equity against peers.

### 2. B2B Market & M&A Screening
1. Call `search_entities` with `country_code: "FR"` and structured filters (e.g., `enterprise_category: "PME"`, `officer_age_min: "60"`, `turnover_min: "2000000"`, `exclude_activity_code: "64.20Z,68.20B"` for SME succession targets, or `turnover_growth_min: "20"` for high-growth companies).

### 3. UBO and Corporate Group Mapping
1. Call `get_entity_graph` on the target company to list parent holdings, subsidiaries, beneficial owners (`control`), and shared directors (`appointment`).
2. Follow parent or subsidiary IDs with `get_entity` or `get_entity_graph` to trace multi-tier structures.

### 4. French Real Estate & Catchment Analysis
1. Call `get_commune_real_estate` with a commune name or 5-digit INSEE code (e.g. `33063` Bordeaux, `75115` Paris 15e) to inspect DVF €/m² and INSEE Filosofi 2023 income & affordability.
2. Call `get_entity` with `records: ["ownership", "risk", "label", "notice"]` to inspect corporate land parcels (MAJIC), Géorisques SSP soil-pollution risks, and RGE/EPV certifications.

## National Identifier Formats

- `FR`: 9-digit SIREN (14-digit SIRET is normalized automatically)
- `GB`: 8-character Companies House number (zero-padded, e.g. `00000006`)
- `US`: SEC EDGAR CIK, state registry ID (`NY-...`, `TX-...`, `CO-...`, `CT-...`, `OR-...`, `PA-...`, `DE-...`, `HI-...`), or `EIN-...`
- `DE`: Handelsregister identifier
- `NO` / `FI` / `IE` / `AU` / `JP` / `BE` / `SE` / `CA` / `SG`: national registry number
- Global: 20-character ISO 17442 LEI
