---
name: folio-due-diligence
description: Run complete corporate KYC/KYB and M&A due diligence across 26 countries using Folio MCP (identity, active & former directors, beneficial owners, financials, group graph, sanctions, PEP, ICIJ Offshore Leaks, and ESG/compliance signals).
---

# Folio Corporate Due Diligence (KYB / KYC / M&A)

Use this workflow whenever a user asks for due diligence, KYC/KYB verification, background checks, or corporate analysis on any company across 26 countries (`FR`, `GB`, `US`, `DE`, `BE`, `CH`, `ES`, `LU`, `NO`, `FI`, `IE`, `EE`, `LT`, `RO`, `SE`, `DK`, `CZ`, `NL`, `IT`, `PL`, `SK`, `AU`, `JP`, `CA`, `SG`, plus global GLEIF LEI).

## Workflow

1. **Resolve the entity**: If no register ID (SIREN, Company Number, CIK, UID, Org.nr) is supplied, call `search_entities` with `q` and `country_code` (or `"ALL"`).
2. **Pull the full dossier**: Call `get_entity(country_code, id)` (compact Markdown default). Extract legal identity, status, legal form, share capital, active and former officers, beneficial owners (UBOs), financial history, regulatory alerts, real-estate portfolio, and ESG metrics (Egapro, GHG Scope 1/2/3).
3. **Trace ownership and governance**: Call `get_entity_graph(country_code, id, depth=1)` to map parents, subsidiaries, holdings, and shared-officer links.
4. **Screen sanctions**: Call `screen_sanctions(q=<company_name>)` (and key natural-person officers when requested) across 6 official regimes (FR DG Trésor, EU, UN, US OFAC, UK FCDO, CH SECO).
5. **Benchmark financials (FR)**: When a French NAF/APE code is present, call `get_sector_benchmarks(activity_code=<naf>)` to position turnover and margins against P25/P50/P75 sector peers.

## Rules

- Always cite the official register identifiers, dates, and publisher provenance returned by Folio.
- Never fabricate missing figures; explicitly state when a register does not publish a field.
- Note that ICIJ Offshore Leaks or PEP mentions are factual public references and do not imply illegality.
