# Folio MCP

Public skill, plugin manifest and registry metadata for the [Folio](https://folio.ordalie.com) remote MCP server, published by Ordalie.

The MCP endpoint is a remote Streamable HTTP server:

```text
https://folio.ordalie.com/mcp
```

Anonymous access is enough for lookups against Folio's local registers. Pass `Authorization: Bearer <FOLIO_API_KEY>` only if you need a live upstream refresh.

This repository does not contain the Folio server source.

## Connect

Claude Code:

```bash
claude mcp add --transport http folio https://folio.ordalie.com/mcp
```

Cursor, Codex, Windsurf, OpenClaw, Orb and other MCP clients: add a Streamable HTTP server at `https://folio.ordalie.com/mcp`. Onboarding snippets also live at [folio.ordalie.com/agents](https://folio.ordalie.com/agents).

## Agent skill

```bash
npx skills add OrdalieTech/folio-mcp
```

The skill is in `skills/folio/SKILL.md`.

## Markdown dossiers

```bash
curl -H "Accept: text/markdown" https://folio.ordalie.com/company/FR/775670417
curl https://folio.ordalie.com/company/FR/775670417.md
```

## Official MCP Registry

The listing name is `io.github.OrdalieTech/folio`. Publishing is done by the GitHub Actions workflow in this repository, via OIDC, when a `v*` tag is pushed.

## Links

- Product: https://folio.ordalie.com
- MCP: https://folio.ordalie.com/mcp
- Onboarding: https://folio.ordalie.com/agents
- OpenAPI: https://folio.ordalie.com/openapi.json
- llms.txt: https://folio.ordalie.com/llms.txt
