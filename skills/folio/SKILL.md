---
name: folio
description: Query 80M+ official companies across 28 national registries + global GLEIF LEI, directors, sourced control chains, 8 sanctions & cross-debarment regimes, financial benchmarks, indexed corporate filings, and French real estate (DVF + Filosofi + MAJIC + copropriétés) using Folio by Ordalie (zero-auth Remote MCP and Markdown dossiers).
---

# Folio Legal-Entity Intelligence

Use Folio (`https://folio.ordalie.com`) to run corporate due diligence, B2B market screening, ownership and control-chain tracing, sanctions and portfolio screening, financial benchmarking, filing search, and French real-estate analysis directly from official public registers.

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

`POST /mcp` is zero-auth for standard read-only lookups. Pass `Authorization: Bearer <FOLIO_API_KEY>` only when you need higher rate limits. Programmatic CSV/XLSX exports and watchlists live under `/v1/*` (require an `api-key` header); `/public/*` is browser-only.

## Direct Markdown Dossiers (No MCP Required)

Every company, real-estate, and benchmark page returns compact Markdown via `Accept: text/markdown` or a `.md` URL suffix:

- `GET https://folio.ordalie.com/company/FR/775670417-lvmh-moet-hennessy-louis-vuitton.md`
- `GET https://folio.ordalie.com/real-estate/FR/33063-bordeaux.md`

## Available MCP Tools (5 orthogonal tools)

1. **`search`**: Unified search across `kind="company" | "person" | "property" | "document"`:
   - `kind="company"`: Search 80M+ entities across 28 national registries (`country_code`, `q`, `region`, `department`, `postal_code`, `activity_code`, `exclude_activity_code`, `legal_form_code`, `status`, `turnover_min/max`, `net_income_min/max`, `share_capital_min/max`, `turnover_growth_min/max`, `net_margin_min/max`, `enterprise_category`, `workforce_min`, `is_ess`, `is_mission`, `officer_age_min/max`, `has_corporate_officer`, `has`, `bodacc_event`, `page`/`per_page` or `limit`/`offset`).
   - `kind="person"`: Search French natural-person corporate officers.
   - `kind="property"`: Search French parcels by address/bbox or screen French property rights and copropriétés without `q` (`property_kind="all|ownership|copropriete"`, `department`, `commune`, `siren`, `min_lots`).
   - `kind="document"`: Full-text search across indexed French RNE filings (`q`, `country_code`) or co-mention lookup (`mentions_for="<siren>"`).
2. **`get_entity`**: Retrieve a canonical entity dossier in compact Markdown by default (`country_code`, `id`, `kind`, `format`, `records` across 32 record types, `records_limit`) **or** compare 2–10 companies side by side via `entities=[{"country_code":"FR","id":"..."}, ...]`.
3. **`get_graph`**: Traverse a French relationship network (`mode="network"`, `depth`, `edge_types`, `limit`) **or** trace a company's sourced multi-hop control chain with cycle detection and distinct `auditor` / `shareholder` / `control` edges (`mode="control_chain"`). A mandate alone cannot establish beneficial ownership.
4. **`screen`**: Check a name (`q`) against 8 official sanctions & cross-debarment regimes, PEPs, and debarment lists **or** screen and prioritize a portfolio of 1–25 entities across countries (`entities=[...]`). Empty results cannot establish clearance; verify hits with the official publisher.
5. **`get_market`**: Fetch French NAF/APE financial benchmarks P10–P90 (`kind="sector"`, `activity_code`, `year`, `revenue_band`) **or** French DVF median prices per m² and INSEE Filosofi income indicators (`kind="real_estate"`, `commune_code` / `commune_name`).

## Built-In MCP Prompts

- `company_due_diligence`
- `sanctions_screening`
- `b2b_market_sourcing`
- `commune_real_estate_brief`

## Core Workflows

### 1. KYB and Corporate Due Diligence
1. Call `search(kind="company", q=..., country_code=...)` to resolve the canonical national identifier.
2. Call `get_entity(country_code=..., id=...)` (Markdown default; select `records` when using `format="json"` to avoid oversized payloads) to inspect identity, financials, directors, UBOs, insolvency/PSE alerts, EU ESMA authorizations, US SEC EDGAR/FDA filings, procurement, patents, ACCO agreements, ESG, and regulatory enforcement.
3. Call `get_graph(mode="control_chain", country_code=..., id=..., depth=2)` for sourced control & ownership structure.
4. Call `screen(q=...)` or `screen(entities=[...])` on the target and key officers.
5. For French companies, call `get_market(kind="sector", activity_code=<naf>)` to benchmark margins against NAF peers.

### 2. B2B Market & M&A Screening
1. Call `search(kind="company", country_code="FR", ...)` with structured filters (e.g., `enterprise_category="PME"`, `officer_age_min=60`, `turnover_min=2000000`, `exclude_activity_code="64.20Z,68.20B"`).
2. Compare the shortlisted 2–10 targets side by side in a single `get_entity(entities=[...])` call.

### 3. French Real Estate & Property Screening
1. Call `get_market(kind="real_estate", commune_name="Bordeaux")` (or 5-digit `commune_code`) for DVF €/m² and INSEE Filosofi income & affordability.
2. Call `search(kind="property", department="75", property_kind="copropriete", min_lots=100)` or `search(kind="property", siren=...)` for French property rights and copropriétés.

## National Identifier Formats

- `FR`: 9-digit SIREN (14-digit SIRET is normalized automatically)
- `GB`: 8-character Companies House number (zero-padded, e.g. `00000006`)
- `US`: SEC EDGAR CIK, state registry ID (`NY-...`, `TX-...`, `CO-...`, `CT-...`, `OR-...`, `PA-...`, `DE-...`, `HI-...`), or `EIN-...`
- `DE` / `BE` / `BR` / `CA` / `CH` / `CZ` / `DK` / `EE` / `ES` / `FI` / `IE` / `IL` / `IT` / `JP` / `LT` / `LU` / `LV` / `NL` / `NO` / `PL` / `RO` / `SE` / `SG` / `SK`: national registry identifier
- Global: 20-character ISO 17442 LEI
