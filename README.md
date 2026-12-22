# Folio: company registers for AI agents

[Français](README.fr.md)

Folio is a hosted MCP server that looks up companies in public registers and names the source of each record. Ask who runs a company, whether it is active or insolvent, what it filed and earned, who owns it, or whether a name appears on a sanctions list.

It accepts a company name, SIREN, SIRET, VAT number, UK company number, CIK or LEI. Coverage is deepest for France (Sirene, RNE, BODACC). It is read-only and works without an account within [usage limits](https://folio.ordalie.com/llms.txt).

```
https://folio.ordalie.com/mcp
```

## Connect

| Client | How |
| --- | --- |
| Claude | [Folio in the Claude directory](https://claude.ai/directory/connectors/ordalie-folio) |
| ChatGPT | [Folio in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b14ffd47b448191aaff6ed52bbf6eaa) |
| Claude Code | `claude mcp add --transport http folio https://folio.ordalie.com/mcp` |
| Claude Code, with the skills | `/plugin install ordalie-folio --marketplace OrdalieTech/folio-mcp` |
| Codex CLI | `codex mcp add folio --url https://folio.ordalie.com/mcp` |
| Gemini CLI | `gemini extensions install https://github.com/OrdalieTech/folio-mcp` |
| Cursor, VS Code, Cline and others | [Setup guide](llms-install.md) |

## What you can ask

- Who are the current directors of Doctolib, and since when?
- Is this supplier still active? Any insolvency proceedings? *Manutan, Gonesse, France*
- Compare the last three annual accounts of Manutan, SIREN 334668852.
- Trace the parent companies and subsidiaries of Tesco PLC, company number 00445790.
- List accounting firms in the Nord department with at least 20 employees.
- Does the name Rosneft appear on a sanctions list?
- What is the median price per m² of a flat in Nantes?

## Tools

| Tool | What it does |
| --- | --- |
| `search` | Finds companies by name or register number, lists French companies by activity (NAF), area, size, revenue or insolvency, and searches French officers, properties and filings |
| `get_entity` | Reads a company record: identity, status, directors, annual accounts, filings, legal notices, establishments. Compares 2 to 10 companies |
| `get_graph` | Traces parent companies, subsidiaries, disclosed shareholders and shared directors |
| `screen` | Compares a name with sanctions, asset freeze and debarment lists from France, the EU, the UN, the US (OFAC SDN), the UK, Switzerland, Canada and the World Bank |
| `get_market` | Gives French sector ratios by NAF code and property sale prices by commune |

Answers come as Markdown by default. `format="json"` returns structured fields with their sources. The `folio://vocabulary` resource lists the record types available in each country.

Five prompts are included: `company_due_diligence`, `sanctions_screening`, `fr_act_review`, `b2b_market_sourcing` and `commune_real_estate_brief`.

## Coverage and limits

- France has the most record types. Directors, accounts or filings are available for some other countries, including the United Kingdom. Several countries only have GLEIF records, which cover entities with a Legal Entity Identifier (LEI).
- Folio does not issue Kbis extracts.
- French beneficial owner declarations (RBE) are not available on public access. A shareholding or a mandate alone does not identify a beneficial owner.
- A sanctions check without a match is not clearance. Candidates need to be confirmed with the publisher of the list.
- A failed or empty search does not prove that a company does not exist.
- Some companies object to the use of their data for prospecting. Folio returns this as `commercial_use_opt_out`.

## Check an answer yourself

> Find OVH in Roubaix and confirm SIREN 424761419. For the accounts closed on 31 August 2025, give the BODACC record ID, publication date and link.

The answer should match the [BODACC notice](https://www.bodacc.fr/pages/annonces-commerciales-detail/?q.id=id:C202600111941). The same record is readable without an agent at [folio.ordalie.com/company/FR/424761419](https://folio.ordalie.com/company/FR/424761419), and as Markdown with `Accept: text/markdown`.

## Skills

Skills give an agent a method for a recurring task. They need the server above.

```sh
npx skills add OrdalieTech/folio-mcp
```

- [folio](skills/folio/SKILL.md): look up a company and cite the source of each fact
- [folio-due-diligence](skills/folio-due-diligence/SKILL.md): vet a supplier, client or acquisition target
- [folio-b2b-screening](skills/folio-b2b-screening/SKILL.md): build a list of French companies and compare them with their sector
- [folio-sanctions-pep](skills/folio-sanctions-pep/SKILL.md): review sanctions, debarment and public office matches
- [folio-french-real-estate](skills/folio-french-real-estate/SKILL.md): sale prices, parcels and company property rights in France

## Reference

[Agent guide](https://folio.ordalie.com/agents) · [llms.txt](https://folio.ordalie.com/llms.txt) · [HTTP API](https://folio.ordalie.com/openapi.json) (key required) · [Terms](https://folio.ordalie.com/terms), including commercial use and higher limits · [Privacy](https://folio.ordalie.com/privacy) · [support@ordalie.com](mailto:support@ordalie.com)

Folio is published by [Ordalie](https://ordalie.com), a French company, and is not affiliated with the registers it reads. The skills and manifests in this repository are under the [MIT license](LICENSE). The server is a hosted service and its source is not published here.
