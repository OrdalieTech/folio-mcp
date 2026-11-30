---
name: folio
description: Query 35M+ companies, directors, ownership graphs, sanctions, financial benchmarks, and French real estate using Folio by Ordalie (zero-auth Remote MCP and Markdown dossiers).
---

# Folio Legal-Entity Intelligence

Use Folio (`https://folio.ordalie.com`) to run corporate due diligence, ownership graph tracing, sanctions screening, financial benchmarking, and French real-estate analysis directly from official registers.

## Setup (Zero-Auth Remote MCP)

Connect any MCP-compatible agent (Claude Code, Cursor, Codex, Windsurf, OpenClaw, Orb):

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

Fetch any company directly as compact 2-4 KB Markdown:

```bash
curl -H "Accept: text/markdown" https://folio.ordalie.com/company/FR/775670417
# or
curl https://folio.ordalie.com/company/FR/775670417.md
```

## Available MCP Tools

1. `search_entities`: Search companies or persons by name, identifier, country (`country_code`), status, NAF/SIC `activity_code`, `postal_code`, or turnover range.
2. `get_entity`: Retrieve a canonical entity dossier (`format: "markdown"` by default for low token usage, or `"json"`). Supports `records` and `records_limit`.
3. `get_entity_graph`: Explore 1-hop relationships (directors, beneficial owners, parent companies, subsidiaries).
4. `screen_sanctions`: Screen any company or person name against 6 official sanctions regimes (FR DG Tresor, EU, UN, US OFAC SDN, UK OFSI, SECO).
5. `get_sector_benchmarks`: Fetch NAF/APE financial benchmark cohorts (turnover, EBITDA, net margin, equity ratios).

## Core Workflows

### 1. KYB and Corporate Due Diligence
1. Call `search_entities` with the company name and ISO-2 `country_code` (e.g. `FR`, `GB`, `US`, `DE`) to resolve the canonical national identifier.
2. Call `get_entity` with `format: "markdown"` to inspect identity, insolvency alerts, financials, officers, and official sources.
3. Call `screen_sanctions` on the company name and key directors.
4. For French companies, call `get_sector_benchmarks` with the company's NAF code to compare margins and equity against peers.

### 2. UBO and Corporate Group Mapping
1. Call `get_entity_graph` on the target company to list parent holdings, subsidiaries, beneficial owners (`control`), and shared directors (`appointment`).
2. Follow parent or subsidiary IDs with `get_entity` or `get_entity_graph` to trace multi-tier structures.

### 3. French Real Estate and Public Procurement
1. Call `get_entity` with `records: ["ownership", "grant", "label", "notice"]` to inspect land parcels, official notices (BODACC), and certifications.

### 4. Sanctions Screening
1. Call `screen_sanctions` with the exact entity or individual name.
2. Cross-check any match against `get_entity` identifiers (date of creation, country, aliases) before flagging a hit.

## National Identifier Formats

- `FR`: 9-digit SIREN (14-digit SIRET is normalized automatically)
- `GB`: 8-character Companies House number (zero-padded, e.g. `00000006`)
- `US`: SEC EDGAR CIK (up to 10 digits)
- `DE`: Handelsregister identifier
- `SG`: ACRA UEN
- `CA`: Corporations Canada number
- Global: 20-character ISO 17442 LEI
