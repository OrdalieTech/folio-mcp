---
name: folio-due-diligence
description: Run complete corporate KYC/KYB and M&A due diligence across 28 national registries + global GLEIF LEI using Folio MCP (identity, directors, beneficial owners, sourced control chains, financials, side-by-side comparisons, 8 sanctions regimes, PEPs, ICIJ Offshore Leaks, filings, and ESG/compliance signals).
---

# Folio Corporate Due Diligence (KYB / KYC / M&A)

Use this workflow whenever a user asks for due diligence, KYC/KYB verification, background checks, or corporate analysis on any company across 28 national registries (`AU`, `BE`, `BR`, `CA`, `CH`, `CZ`, `DE`, `DK`, `EE`, `ES`, `FI`, `FR`, `GB`, `IE`, `IL`, `IT`, `JP`, `LT`, `LU`, `LV`, `NL`, `NO`, `PL`, `RO`, `SE`, `SG`, `SK`, `US`) plus global GLEIF LEI (200+ countries).

## Workflow

1. **Resolve the entity**: If no register ID (SIREN, Company Number, CIK, UID, Org.nr, LEI) is supplied, call `search(kind="company", q=..., country_code=...)` (or `country_code="ALL"`).
2. **Pull the full dossier (or compare peers)**:
   - Single entity: call `get_entity(country_code, id)` (compact Markdown default; when requesting `format="json"`, specify `records=[...]` to keep payloads compact). Extract identity, status, share capital, active/former officers, beneficial owners (UBOs), financial history, regulatory alerts (ESMA, SEC EDGAR, FDA, AMF/ACPR/ADLC/CNIL/DGCCRF), procurement (TED/BOAMP), patents, real-estate portfolio, and ESG metrics.
   - Multi-entity comparison: pass `entities=[{"country_code": ..., "id": ...}, ...]` (2–10 entities) to `get_entity` for a side-by-side comparison.
3. **Trace ownership and control**:
   - Call `get_graph(mode="control_chain", country_code, id, depth=2)` for a sourced multi-hop control chain with cycle detection and distinct `auditor` / `shareholder` / `control` edges.
   - Call `get_graph(mode="network", country_code, id, depth=1)` for broader officer and relational links.
4. **Search corporate filings (FR)**: When checking capital changes, statutory events, or co-mentioned counterparties, call `search(kind="document", q=..., country_code="FR")` or `search(kind="document", mentions_for=<siren>)`.
5. **Screen sanctions & PEPs**: Call `screen(q=<company_name>)` (or batch up to 25 entities/officers with `screen(entities=[...])`) across 8 official sanctions & cross-debarment regimes, PEPs, and debarment lists.
6. **Benchmark financials (FR)**: When a French NAF/APE code is present, call `get_market(kind="sector", activity_code=<naf>)` to position turnover and margins against P10–P90 sector peers.

## Rules

- Always cite official register identifiers, dates, and publisher provenance returned by Folio, and check source outcomes for any unanswered upstream records.
- Never fabricate missing figures; explicitly state when a register does not publish a field.
- A corporate mandate alone does not establish beneficial ownership; empty sanctions results do not establish clearance.
- Note that ICIJ Offshore Leaks or PEP mentions are factual public references and do not imply illegality.
