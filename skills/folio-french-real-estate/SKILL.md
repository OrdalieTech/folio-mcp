---
name: folio-french-real-estate
description: Analyze French real-estate prices per m² (DGFiP DVF), local household income and affordability (INSEE Filosofi), and corporate real-estate portfolios (MAJIC) via Folio MCP.
---

# Folio French Real Estate & Territorial Intelligence

Use this workflow for French municipal real-estate pricing, investment analysis, affordability comparisons, or corporate land-ownership due diligence.

## Workflow

1. **Commune market brief**: Call `get_commune_real_estate(commune=<city_or_insee>)` to obtain DGFiP DVF median prices per m² (apartments, houses, commercial premises), transaction volumes, price quartiles, and INSEE Filosofi median standard of living, poverty rate, and 50 m² affordability ratio.
2. **Corporate real-estate portfolio**: Call `get_entity(country_code="FR", id=<siren>)` to inspect the company's MAJIC cadastral portfolio cross-referenced with local DVF median prices per m² (`company_real_estate_portfolio`).
3. **Compare neighboring markets**: Call `get_commune_real_estate` on multiple municipalities to benchmark yield, entry price, and household purchasing power.
