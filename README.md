# Folio by Ordalie

Folio looks up companies in public registers and names the source of each record. This plugin adds the Folio connector and five skills for recurring company research.

## What you can ask

- Who are the current directors of Doctolib, and since when?
- Is this supplier still active? Any insolvency proceedings?
- Compare the last three annual accounts of Manutan, SIREN 334668852.
- Trace the parent companies and subsidiaries of Tesco PLC, company number 00445790.
- Does the name Rosneft appear on a sanctions list?

## Skills

- **folio**: identifies a company by name, SIREN, SIRET, VAT number, UK company number, CIK or LEI, then reads its record and cites the source of each fact.
- **folio-due-diligence**: prepares a file on a supplier, client or acquisition target, with directors, accounts, filings, insolvency notices and ownership links.
- **folio-b2b-screening**: lists French companies by activity, area, size or revenue and compares them with their sector.
- **folio-sanctions-pep**: compares a name with public sanctions, asset freeze and debarment lists, and reviews public office notices.
- **folio-french-real-estate**: looks up sale prices, parcels and company property rights in France.

## What the plugin connects to

The plugin contains text files only. It has no hooks, scripts, commands or packages, and runs nothing on your computer.

It declares one remote MCP server, `https://folio.ordalie.com/mcp`, run by Ordalie. When Claude uses a Folio tool, the company name, identifier or filters in that request are sent to this server, which returns register records. The five tools are read-only. No account is needed within usage limits. The [privacy policy](https://folio.ordalie.com/privacy) covers how requests are handled.

## Coverage and limits

France has the most record types, including Sirene, the RNE and BODACC. Directors, accounts or filings are available for some other countries, including the United Kingdom. Several countries only have GLEIF records, which cover entities with a Legal Entity Identifier.

Folio does not issue Kbis extracts. French beneficial owner declarations are not available on public access. A sanctions check without a match is not clearance, and candidates need to be confirmed with the publisher of the list.

## Contact

[Terms](https://folio.ordalie.com/terms) · [Privacy](https://folio.ordalie.com/privacy) · [support@ordalie.com](mailto:support@ordalie.com)

Published by [Ordalie](https://ordalie.com), which is not affiliated with the registers Folio reads. MIT license.
