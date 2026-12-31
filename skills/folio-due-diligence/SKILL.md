---
name: folio-due-diligence
description: Prepares a sourced due diligence or KYB file on a supplier, client or acquisition target. Covers identity, directors, annual accounts (bilans), filings, insolvency notices and ownership links. Use when the user asks Folio or Ordalie to vet, verify or review a company, or to trace its shareholders or beneficial owners. Requires the Folio MCP server.
---

# Corporate due diligence

Folio is a hosted service run by Ordalie, the author of this plugin. Lookups leave the computer: each tool call sends its arguments, such as names, register numbers and addresses, to `folio.ordalie.com`.

Use the read-only Folio MCP tools for the question asked. Identify the company before researching related people or entities.

1. **Resolve the company.** Use the supplied country and register ID, or call `search` by name and country. If several companies fit, compare the address and registration number or ask for clarification. GLEIF-only coverage is limited to entities with a Legal Entity Identifier. A GLEIF record alone cannot confirm current national registration.
2. **Check the records.** Call `get_entity` with `country_code`, string `id` and `format="json"`. Request only relevant groups, such as `records=["accounts","filing","appointment"]`. Read `attribute_sources`, record references and source outcomes. If a date or figure is missing, report it as unknown. Compare periods, currencies and consolidation scope before drawing a financial conclusion.
3. **Trace control when requested.** Use `get_graph` with `mode="control_chain"` and the company identifiers. Inspect `hops[].source`, role, direction, dates, cycles and incomplete branches. A mandate, a shareholding or GLEIF accounting consolidation alone cannot identify a beneficial owner. Identify a beneficial owner only from an explicit declaration about an individual.
   - In `control_chain` JSON, a `shareholder` hop with `hops[].source` set to `fr.amf.bdif` or `fr.amf.oam` can represent a voting-rights-only threshold disclosure. Check the disclosure under `control` in the issuer’s `get_entity` result or read the original notice. Report voting rights separately from any disclosed share of capital and verify current holdings independently.
   - Preserve the categories and ranges in UK significant control statements (`gb.psc`). Latvia reports beneficial owner declarations (`lv.ur`) separately from registered shareholdings.
   - Public dossiers, MCP `get_entity` and the `network` mode exclude French INPI declarations (`fr.rbe`). Only `get_graph` with `mode="control_chain"`, an accredited key and configured INPI access can return them over MCP. Keep restricted results private and out of shared caches.
   - In `folio://vocabulary`, `configured` describes server setup. When `requires_register_access` is true, the caller also needs separate register access. The separate `fr.infogreffe` source requires authenticated HTTP and the caller’s own register credentials.
4. **Investigate specific events.** For French filing text, call `search` with `kind="document"`, `country_code="FR"`, the company’s `entity_id` and the relevant `q`. The `fr_act_review` prompt accepts a `siren` and public keywords in `q`. Match the document to the INPI filing inventory and check the original PDF before quoting. A mention in a filing alone cannot establish a relationship.
5. **Handle list checks separately.** When requested, use `screen` with the company name in `q` and `format="json"`. Report `screening.publication_state`, any `partial_match_limited_lists` and whether `has_more_results` is true. Verify candidates with the publisher. An empty response cannot establish clearance.

Lead with the company ID and the answer to the user’s question. For each material finding include the source, reference or link, relevant date and any conflict or gap. Distinguish the date of the event from the date the source was checked. Avoid inferring wrongdoing from a public mention.
