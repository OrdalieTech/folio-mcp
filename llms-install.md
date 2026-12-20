# Connect Folio to your agent

Choose one method. Folio’s read-only remote MCP server uses Streamable HTTP at `https://folio.ordalie.com/mcp`. Public trials need no Folio key within usage limits. [Commercial integration and higher throughput](https://folio.ordalie.com/terms) require an authorized key. Your client may ask you to sign in or approve access. Keep your existing approval settings.

## Claude and ChatGPT

Open [Folio in Claude](https://claude.ai/directory/connectors/ordalie-folio) or [Folio in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b14ffd47b448191aaff6ed52bbf6eaa) if the connector is available in your workspace. If your client offers custom remote MCP servers, you can enter the endpoint directly. See the [Folio agent guide](https://folio.ordalie.com/agents) for other client options.

## Cursor

Open [Folio in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=folio&config=eyJ1cmwiOiJodHRwczovL2ZvbGlvLm9yZGFsaWUuY29tL21jcCJ9) if your browser supports the app link. You can also merge this entry into your project's `.cursor/mcp.json`.

```json
{"mcpServers":{"folio":{"url":"https://folio.ordalie.com/mcp"}}}
```

## Claude Code

```sh
claude mcp add --transport http folio https://folio.ordalie.com/mcp
```

## Codex CLI

```sh
codex mcp add folio --url https://folio.ordalie.com/mcp
```

## VS Code with Copilot

Open [Folio in VS Code](vscode:mcp/install?%7B%22name%22%3A%22folio%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Ffolio.ordalie.com%2Fmcp%22%7D) if your browser supports the app link.

To add it manually, run **Chat: Open Customizations** with Copilot selected. Choose **MCP Servers** → **Add Server** → **HTTP**. Enter the endpoint above and the name `folio`. Choose the intended scope. [Microsoft’s setup guide](https://code.visualstudio.com/docs/agent-customization/mcp-servers)

## Cline extension

In Cline’s MCP server settings, merge the `folio` entry with any existing servers. [Cline’s transport settings](https://docs.cline.bot/mcp/mcp-overview)

```json
{"mcpServers":{"folio":{"type":"streamableHttp","url":"https://folio.ordalie.com/mcp"}}}
```

## Other clients

If the client supports custom remote MCP servers, choose Streamable HTTP, enter the endpoint and name it `folio`. Check the connection before relying on an answer.

## Check the connection

1. Open a session with Folio enabled. Look for `search`, `get_entity`, `get_graph`, `screen` and `get_market` in the tool list.
2. Try the [company lookup](README.md#try-one-company). Verify the returned identifier and a source before relying on the answer. If the result is partial, report what is unknown.
3. On HTTP 429, wait for `Retry-After`. For authorized MCP access, configure the `Authorization` Bearer token in the client’s secret settings. Keep keys out of prompts and shared files.
