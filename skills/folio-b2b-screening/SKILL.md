---
name: folio-b2b-screening
description: Screen and shortlist B2B acquisition targets, suppliers, or prospects across France and 25+ countries using Folio's structured financial, sector, regional, and BODACC screening filters.
---

# Folio B2B & M&A Market Screening

Use this workflow when a user wants to build a target list, shortlist acquisition candidates, screen suppliers, or analyze a market segment.

## Workflow

1. **Translate criteria into structured `search_entities` filters**:
   - Geography: `country_code`, `region` (`IDF`, `ARA`, `PACA`, `OCC`, `NAQ`, `HDF`, `GES`, `PDL`, `BRE`, `NOR`), `department` (comma-separated, e.g. `"75,92,93,94"`), `postal_code`.
   - Sector: `activity_code` (e.g. `"62.01Z"`), `exclude_activity_code` (e.g. `"64.20Z,68.20B"` to exclude holdings and real-estate SCIs).
   - Size & Financials: `turnover_min`/`max`, `net_income_min`/`max`, `turnover_growth_min`, `net_margin_min`, `share_capital_min`, `workforce_min`, `enterprise_category` (`PME`, `ETI`, `GE`).
   - Governance & Signals: `officer_age_min`/`max` (transmission targets), `has_corporate_officer`, `bodacc_event` (`insolvency`, `capital_increase`, `officer_change`, `hq_transfer`, `business_sale`), `has` (`contract`, `ownership`, `listing`, `insolvency`), `is_ess`, `is_mission`.
2. **Inspect top candidates**: Call `get_entity` on the highest-priority matches for full financials, directors, and risks.
3. **Contextualize with sector norms**: Call `get_sector_benchmarks(activity_code)` for French cohorts.

## Output

- Present a clean Markdown comparison table (Name, ID, City, Turnover, Net Income / Margin, Workforce, Key Signal) with canonical `https://folio.ordalie.com/company/...` links.
