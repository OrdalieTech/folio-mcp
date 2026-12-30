---
name: folio-sanctions-pep
description: Compares a person or company name with public sanctions, asset freeze and debarment lists and reviews public office (PEP) notices. Use when the user asks Folio or Ordalie for sanctions screening, KYC or onboarding checks, or whether a name is on the OFAC, EU, UN or UK list. Requires the Folio MCP server.
---

# Public list review

Folio is a hosted service run by Ordalie, the author of this plugin. Lookups leave the computer: each tool call sends its arguments, such as names, register numbers and addresses, to `folio.ordalie.com`.

Use Folio’s read-only `screen` tool for sanctions and debarments. Separate the identity of the subject from each candidate match.

1. For a name, supply `q` and `format="json"`. For 1–25 identified subjects, supply only `entities` and `format="json"`. Each reference has `country_code`, string `id` and `kind` set to `company` or `person`. Resolve ambiguous identities first. A French person key can group namesakes. For a name search, `has_more_results` only describes pagination. If `partial_match_limited_lists` is present, name the affected lists and try a more specific name. Their partial match totals may omit candidates even on the last page. Exact matches are checked separately.
2. Inspect `screening.publication_state` and `screening.files`. If incomplete, name the affected files and last verification dates when available. If unknown, state that publication checks were unavailable. A checked edition describes Folio’s files only.
3. For each candidate, verify the publisher, list type, reference, date and corroborating identifiers against the original entry. Keep a name-only hit unresolved. If the publisher is unavailable, state what needs verification. Keep sanctions and debarments separate. Report any insolvency, disqualification or regulator `alerts` separately from list matches.
4. Report the subject, scope, limitations and evidence links. An empty result cannot establish clearance. Escalate unresolved candidates for human review before an adverse decision.

Check for public office separately. On an identified dossier, use `get_entity` with `records=["notice"]` and inspect notices from `pep`. Verify candidates with the publisher. A name match alone cannot establish identity or misconduct. Publication checks in `screen` do not cover public office.
