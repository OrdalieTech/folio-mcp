---
name: folio-french-real-estate
description: Compare French commune sale prices and inspect published parcel or company property rights with Folio. Separate sales, ownership and copropriété management.
---

# French property research

Use the Folio MCP tool that matches the question.

- **Commune prices.** For Bordeaux, pass `{"kind":"real_estate","commune_code":"33063","format":"json"}` to `get_market`. A `commune_name` also works. Confirm the commune, property type, sales period, unit and sample size before comparing medians. A commune median cannot establish a parcel’s value or rental yield.
- **Parcel sales.** Use `search` with `kind="property"` and an address in `q` or a `bbox`. Confirm the cadastral ID, then call `get_entity` with `kind="property"`, `country_code="FR"`, that `id` and `records=["sale"]`. Check the sale date, price and scope of each transaction.
- **Company rights.** Search `kind="property"` with `siren`, `commune` or `department` and select `property_kind="ownership"` or `"copropriete"`. A syndic mandate alone cannot establish ownership. Request `records=["ownership"]` on the company for its published rights. A registration’s lot count covers the whole copropriété.

Cite the publisher, date and source link when available. Report missing, partial or truncated results. An absent match cannot establish that the company owns no property.
