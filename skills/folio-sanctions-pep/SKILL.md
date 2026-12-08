---
name: folio-sanctions-pep
description: Run multi-regime sanctions, enforcement, PEP, and offshore-leaks compliance checks on companies and individuals using Folio MCP.
---

# Folio Sanctions, Enforcement & PEP Compliance Screening

Use this workflow for AML/CFT, KYC/KYB, counterparty onboarding, and reputational risk screening.

## Workflow

1. **Multi-regime sanctions check**: Call `screen_sanctions(q=<name>)` to check FR DG Trésor, EU, UN, US OFAC SDN, UK FCDO/OFSI, and CH SECO lists.
2. **Entity & officer cross-check**: Resolve the company via `search_entities` + `get_entity` to inspect regulatory enforcement alerts (AMF blacklist, ACPR sanctions, Competition Authority, DGCCRF, CNIL), active insolvencies, ICIJ Offshore Leaks cross-references, and Politically Exposed Person (PEP) mentions.
3. **Network contagion check**: Call `get_entity_graph` to verify whether parent entities, subsidiaries, or key officers carry sanctions or insolvency risk.

## Compliance Hygiene

- Distinguish clearly between binding sanctions listings, regulatory sanctions, active insolvencies, and informational public references (PEP / ICIJ).
- Always include exact list names, listing dates, and official source links.
