---
name: folio-french-real-estate
description: Analyze French real-estate prices per m² (DGFiP DVF), local household income and affordability (INSEE Filosofi), copropriété & property-rights screening, and corporate real-estate portfolios (MAJIC) via Folio MCP.
---

# Folio French Real Estate & Territorial Intelligence

Use this workflow for French municipal real-estate pricing, investment analysis, affordability comparisons, copropriété screening, or corporate land-ownership due diligence.

## Workflow

1. **Commune market brief**: Call `get_market(kind="real_estate", commune_name=<city>)` (or 5-digit `commune_code`, e.g. `"33063"`, `"75115"`) to obtain DGFiP DVF median prices per m² (apartments, houses, commercial premises), transaction volumes, price quartiles, and INSEE Filosofi median standard of living, poverty rate, and 50 m² affordability ratio.
2. **Screen French properties & copropriétés**: Call `search(kind="property", ...)` to find parcels by address/bbox (`q`, `bbox`) or screen French property rights and copropriétés directly without `q` (`property_kind="all|ownership|copropriete"`, `department`, `commune`, `siren`, `min_lots`).
3. **Corporate real-estate portfolio**: Call `get_entity(country_code="FR", id=<siren>)` (or `records=["ownership", "risk", "label", "notice"]` in JSON mode) to inspect a company's MAJIC cadastral portfolio cross-referenced with local DVF median prices per m² and Géorisques SSP environmental risks.
4. **Compare neighboring markets**: Call `get_market(kind="real_estate", ...)` across multiple municipalities to benchmark yield, entry price, and household purchasing power.
