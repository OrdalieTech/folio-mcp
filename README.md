# Folio by Ordalie

Look up a company by register ID, read a filing and see which source supports the answer. Folio gives agents five read-only MCP tools. The records you can retrieve depend on the country, publisher and public disclosure rules.

## Try one company

[Connect Folio](llms-install.md) over Streamable HTTP at `https://folio.ordalie.com/mcp`. Public trials need no Folio account or key within usage limits. [Commercial integration and higher throughput](https://folio.ordalie.com/terms) require an authorized key. Your client may require sign-in or administrator approval.

**English**

> Find OVH in Roubaix and confirm SIREN 424761419. Read up to 25 notices with get_entity in JSON. For the accounts closed on 31 August 2025, cite the BODACC record ID, publication date and link. If the notice is missing, say so.

**Français**

> Retrouve OVH à Roubaix et vérifie le SIREN 424761419. Lis jusqu’à 25 avis avec get_entity en JSON. Pour le dépôt des comptes clos le 31 août 2025, cite l’identifiant BODACC, la date de publication et le lien. Si l’avis manque, signale-le.

With the country and SIREN, call `get_entity` directly. If you only have the name and location, start with `search` using `q="OVH"`, `country_code="FR"` and `postal_code="59100"`. Confirm the SIREN before using these arguments.

```json
{"country_code":"FR","id":"424761419","records":["notice"],"records_limit":25,"format":"json"}
```

Check the returned country and identifier before quoting a fact. Follow the source references when available. A missing date stays unknown. For this example, check the [BODACC notice](https://www.bodacc.fr/pages/annonces-commerciales-detail/?q.id=id:C202600111941). Distinguish the reporting period end from the publication date. The notice alone cannot establish the filing day.

## Choose a tool

| What you need | Tool and inputs |
| --- | --- |
| Find candidates | `search` by name and country. Select `kind` for companies, people, parcels or indexed documents. Check the identifier and registered address before choosing a result. |
| Read records or compare companies | `get_entity` with `country_code` and `id`. For a comparison, use only `entities` with 2–10 companies and optional `format`. Compare the same periods, currency and consolidation scope. |
| Investigate a relationship | `get_graph` with `mode="network"` for French relationships or `mode="control_chain"` for sourced company links. Check the source, role and date of each link. The graph can be incomplete. |
| Review list candidates | `screen` with `q` for a name or `entities` for 1–25 companies and people. Verify identity and list type with the publisher. An empty result cannot establish clearance. |
| Check a French market | `get_market` with a sector’s activity code or a commune’s INSEE code or name. Report the period and sample size when supplied. |

Markdown is the default. Choose `format="json"` for structured evidence. An anonymous `get_entity` lookup for one ID can consult publishers within their quotas. Other anonymous MCP requests use local or cached data. A failed search leaves the company’s existence unresolved. Where only GLEIF is available, coverage is limited to entities with a Legal Entity Identifier (LEI).

Read `folio://vocabulary` for the sources and record types supported in each country. Some country indexes contain only GLEIF records linked to local IDs. In `coverage[].sources[]`, `configured` describes server setup. When `requires_register_access` is true, the caller needs separate access to the register. This applies to `fr.rbe` and `fr.infogreffe`.

## French beneficial owners · Bénéficiaires effectifs en France

**English** · Public dossiers, MCP `get_entity` and `get_graph` in `network` mode exclude declarations from the French beneficial ownership register (INPI RBE, `fr.rbe`). Only `get_graph` with `mode="control_chain"` can return relationships derived from those declarations over MCP. This requires an accredited key and configured INPI access on the server. Identify a beneficial owner only from an explicit declaration about an individual.

**Français** · Les fiches publiques, `get_entity` et le mode `network` de `get_graph` excluent les déclarations du registre des bénéficiaires effectifs de l’INPI (RBE, `fr.rbe`). En MCP, seul `get_graph` avec `mode="control_chain"` peut restituer des liens issus de ces déclarations. Il faut une clé habilitée et un accès à l’INPI configuré sur le serveur. Dans le vocabulaire, `configured` décrit la configuration du serveur. Si `requires_register_access` vaut `true`, la source exige un droit d’accès distinct. Seule une déclaration explicite concernant une personne physique permet de la présenter comme bénéficiaire effectif.

**English** · In `control_chain` JSON, a `shareholder` hop with `hops[].source` set to `fr.amf.bdif` or `fr.amf.oam` can represent a voting-rights-only threshold disclosure. Check the disclosure under `control` in the issuer’s `get_entity` result or read the original notice. Report voting rights separately from any disclosed share of capital and verify current holdings independently.

**Français** · Dans le JSON de `control_chain`, un lien `shareholder` dont la source (`hops[].source`) est `fr.amf.bdif` ou `fr.amf.oam` peut correspondre à un franchissement de seuil portant uniquement sur les droits de vote. Vérifiez la déclaration dans le groupe `control` du résultat `get_entity` de l’émetteur ou dans l’avis original. Indiquez les droits de vote séparément de toute part du capital déclarée et vérifiez l’actionnariat actuel auprès d’une source distincte.

## Workflows

Browse the [skills directory](https://www.skills.sh/ordalietech/folio-mcp) or review the workflows in this repository. A skill gives an agent instructions. Connect the server separately. To install just the company lookup workflow with the [Skills CLI](https://github.com/vercel-labs/skills), run the following command.

```sh
npx skills add OrdalieTech/folio-mcp --skill folio
```

- [Company lookup](skills/folio/SKILL.md)
- [Corporate due diligence](skills/folio-due-diligence/SKILL.md)
- [Supplier and market research](skills/folio-b2b-screening/SKILL.md)
- [Sanctions and PEP review](skills/folio-sanctions-pep/SKILL.md)
- [French property research](skills/folio-french-real-estate/SKILL.md)

If your client supports MCP prompts, use `prompts/list` to discover five templates. Request a template with `prompts/get` and review the instructions before calling a tool.

| Prompt | English | Français |
| --- | --- | --- |
| `company_due_diligence` | Review a company’s filings and reported relationships | Vérifier les dépôts et les liens déclarés d’une entreprise |
| `sanctions_screening` | Check possible list matches and coverage gaps | Vérifier les correspondances possibles et les lacunes des listes |
| `fr_act_review` | Locate a clause in a French filing and verify the original PDF | Retrouver une clause dans un acte français et vérifier le PDF original |
| `b2b_market_sourcing` | Find French companies by activity and area | Rechercher des entreprises françaises par activité et territoire |
| `commune_real_estate_brief` | Compare median sale prices in a French commune | Comparer les prix de vente médians dans une commune française |

For `fr_act_review`, provide a valid nine-digit `siren` and public keywords in `q`. The prompt prepares two calls without running them. Only some filings are indexed. Check the original before quoting a passage or page. Keep confidential material and attachments out of the request.

## Other access

Read a public company summary as Markdown, following any redirect to its canonical address.

```sh
curl -fsSL -H 'Accept: text/markdown' https://folio.ordalie.com/company/FR/424761419
```

Programmatic exports and monitoring use the [HTTP API](https://folio.ordalie.com/openapi.json) with an `api-key` header. The `/public/` routes are reserved for same-origin browsers.

[Agent guide](https://folio.ordalie.com/agents) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.OrdalieTech%2Ffolio/versions/latest) · [Domain entry](https://registry.modelcontextprotocol.io/v0.1/servers/com.ordalie.folio%2Ffolio/versions/latest) · [Glama](https://glama.ai/mcp/connectors/com.ordalie.folio/folio) · [Privacy](https://folio.ordalie.com/privacy) · [Terms](https://folio.ordalie.com/terms)
