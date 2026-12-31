---
name: folio-b2b-screening
description: Builds a list of French companies by activity (NAF code), area, size or revenue and compares them with their sector. Use when the user asks Folio or Ordalie for suppliers, prospects, competitors or acquisition targets in France. Requires the Folio MCP server.
---

# Supplier and market research

Folio is a hosted service run by Ordalie, the author of this plugin. Lookups leave the computer: each tool call sends its arguments, such as names, register numbers and addresses, to `folio.ordalie.com`.

Start from the user’s geography, sector and financial criteria. Use Folio's `search` tool. For example, these arguments find French company candidates by activity and minimum reported turnover in euros.

```json
{"kind":"company","country_code":"FR","activity_code":"62.01Z","turnover_min":"2000000","per_page":5,"format":"json"}
```

- Use strings for monetary bounds and workforce filters. Add `department`, `region`, `postal_code`, `has` or `bodacc_event` only when relevant. Consult the current input schema for accepted values. French-specific filters narrow the scope to France.
- Use `page` and `per_page` for company results. Check `scan_incomplete`, `national_index_unavailable`, `partial_countries` and `result_window`. Report a partial count as provisional. An anonymous search covers local or cached data.
- Verify company identity by country and register ID. Compare 2–10 companies with `get_entity` using only `entities` and `format="json"`. For one candidate, use a separate `get_entity` with `country_code`, `id` and `records=["accounts"]` to check the reporting period, currency and consolidation scope.
- For an RGE qualification, request `label` and `establishment` for each company. Match `values.establishment_id` on the `fr.rge` label to an active site’s SIRET from `fr.sirene`. Check the specialty, start date and expiry against the entire requested period. Recommend verifying the site and certificate again with the issuer before deciding.
- Check `commercial_use_opt_out` on each French dossier. Exclude objections from outreach. A missing or false flag gives no permission to contact anyone.
- For a French benchmark, use `get_market` with `kind="sector"`, the same `activity_code` and a matching `year` and `revenue_band` when known. Name the cohort and sample size if supplied.

Show the company ID, matching criteria, source and period for each result. Keep unavailable figures unknown. Explain why a company qualified and which comparisons remain uncertain.
