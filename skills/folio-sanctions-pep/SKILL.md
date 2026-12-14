---
name: folio-sanctions-pep
description: Run single-name or batch portfolio (up to 25 entities) sanctions, cross-debarment, enforcement, PEP, and offshore-leaks compliance checks on companies and individuals using Folio MCP.
---

# Folio Sanctions, Enforcement & PEP Compliance Screening

Use this workflow for AML/CFT, KYC/KYB, counterparty onboarding, portfolio triage, and reputational risk screening.

## Workflow

1. **Multi-regime sanctions & PEP check**:
   - Single name: call `screen(q=<name>)` to check 8 official sanctions & cross-debarment regimes (FR DG Trésor, EU, UN, US OFAC SDN, UK FCDO/OFSI, CH SECO, Canada SEMA, World Bank Cross-Debarment) plus official PEP lists.
   - Portfolio / batch screening: call `screen(entities=[{"country_code": ..., "id": ...}, ...])` for 1–25 companies or individuals across countries in a single call to prioritize hits for review.
2. **Entity & officer cross-check**: Resolve the company via `search(kind="company", ...)` + `get_entity(country_code, id)` to inspect regulatory enforcement alerts (EU ESMA sanctions, US SEC EDGAR / FDA recalls, AMF blacklist, ACPR, ADLC, DGCCRF, CNIL), active insolvencies, ICIJ Offshore Leaks cross-references, and PEP mentions.
3. **Control-chain & network contagion check**: Call `get_graph(mode="control_chain", country_code, id, depth=2)` (and `mode="network"` when checking shared officers) to identify parent holdings, subsidiaries, beneficial owners, or key officers carrying sanctions or insolvency risk, then pass them to `screen(entities=[...])`.

## Compliance Hygiene

- Distinguish clearly between binding sanctions listings, cross-debarments, regulatory enforcement actions, active insolvencies, and informational public references (PEP / ICIJ).
- Always verify candidate matches against the official publisher source; empty results cannot establish clearance.
- Always include exact list names, listing dates, and official source links.
