---
name: folio-b2b-screening
description: Screen, shortlist, and compare B2B acquisition targets, suppliers, or prospects across France and 27+ international registries using Folio's structured financial, sector, regional, filing, and BODACC screening filters.
---

# Folio B2B & M&A Market Screening

Use this workflow when a user wants to build a target list, shortlist acquisition candidates, screen suppliers, or analyze a market segment.

## Workflow

1. **Translate criteria into structured `search(kind="company", ...)` filters**:
   - Geography: `country_code`, `region` (`IDF`, `ARA`, `PACA`, `OCC`, `NAQ`, `HDF`, `GES`, `PDL`, `BRE`, `NOR`), `department` (comma-separated, e.g. `"75,92,93,94"`), `postal_code`.
   - Sector: `activity_code` (e.g. `"62.01Z"`), `exclude_activity_code` (e.g. `"64.20Z,68.20B"` to exclude holdings and real-estate SCIs).
   - Size & Financials: `turnover_min`/`max`, `net_income_min`/`max`, `turnover_growth_min`/`max`, `net_margin_min`/`max`, `share_capital_min`/`max`, `workforce_min`, `enterprise_category` (`PME`, `ETI`, `GE`).
   - Governance & Signals: `officer_age_min`/`max` (transmission targets), `has_corporate_officer`, `bodacc_event` (`insolvency`, `capital_increase`, `officer_change`, `hq_transfer`, `business_sale`), `has` (`contract`, `ownership`, `listing`, `insolvency`), `is_ess`, `is_mission`.
   - Pagination: `page`/`per_page` or `limit`/`offset`.
2. **Compare shortlisted candidates side by side**: Pass the top 2–10 candidates to `get_entity(entities=[{"country_code": ..., "id": ...}, ...])` for an instant structured comparison, or pull individual full dossiers with `get_entity(country_code, id)`.
3. **Contextualize with sector norms (FR)**: Call `get_market(kind="sector", activity_code=<naf>, year=..., revenue_band=...)` for French NAF P10–P90 cohorts.
4. **Portfolio risk triage (optional)**: Run `screen(entities=[...])` (up to 25 shortlisted companies) to flag any sanctions, debarment, or compliance hits before outreach.

## Output

- Present a clean Markdown comparison table (Name, ID, City, Turnover, Net Income / Margin, Workforce, Key Signal) with canonical `https://folio.ordalie.com/company/...` links.
