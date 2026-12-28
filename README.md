# LōD Duo MCP Server

Hosted [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server and REST API for North American electricity market data from [LōD Technologies](https://lod.io/grid-data).

Electricity market data from 9 North American markets (ERCOT, PJM, MISO, SPP, CAISO, NYISO, ISO-NE, IESO, AESO), plus LōD workspace tools, for AI assistants.

## Endpoints

- **MCP Server (Streamable HTTP, OAuth 2.1):** `https://chat.duo.lod.io/mcp`
- **Documentation & API Reference:** https://docs.duo.lod.io/
- **MCP setup guides:** https://docs.duo.lod.io/mcp/connect/
- **OpenAPI Spec:** https://docs.duo.lod.io/openapi/energy-data.json
- **MCP Registry ID:** `io.lod/duo` (see [`server.json`](./server.json))
- **Glama Listing:** https://glama.ai/mcp/connectors/io.lod/duo

## Market Coverage

Real-time and historical electricity market data across 9 North American markets:

- **US:** ERCOT, PJM, MISO, SPP, CAISO, NYISO, ISO-NE
- **Canada:** IESO (Ontario), AESO (Alberta)

Includes nodal and zonal LMP / settlement point prices, system demand, generation fuel mix, battery energy storage (BESS), and forecasts.

## What an assistant can do

The server offers 94 tools. All tools are read-only: an assistant can look up data and settings, but cannot create, change or delete anything through MCP.

- **Energy data:** find datasets and read prices, load, generation, forecasts, peaks, outages and weather for the supported markets.
- **Dashboards:** read dashboards and the dashboard sidebar, browse marketplace templates, and preview a dashboard draft.
- **Rails and alerts:** read rails, triggers, alert definitions, alert destinations and templates, and the history of what was sent.
- **Notifications:** read notification settings, destinations, providers and the notifications that were sent.
- **External data sources:** read the external data sources an organization connected, and their activity, logs and deliveries.
- **Organization and projects:** read your profile, organizations, projects, members, invitations, plan and audit log.
- **Help:** search the LōD help library.

Every tool, with its inputs, is listed at https://docs.duo.lod.io/mcp/tools/.

## Connect

Server URL for every client:

```text
https://chat.duo.lod.io/mcp
```

Authentication is OAuth 2.1 with PKCE. You do not create or paste an API key; each client opens a browser window for LōD sign-in the first time you use it. MCP access is a feature of your organization's plan.

The examples below name the server `lod-energy`, the name the LōD app uses. You can choose another name. Ready-to-copy versions of the JSON configs are in [`examples/`](./examples).

### Claude (claude.ai and Claude Desktop)

Claude connects to remote MCP servers through custom connectors:

1. Go to **Customize**, then **Connectors**.
2. Select **+ Add**, then **Add custom connector**.
3. Enter the name `lod-energy` and the URL `https://chat.duo.lod.io/mcp`, then select **Continue**.
4. Leave the authentication on the detected OAuth settings and select **Add**.
5. Sign in to LōD and select **Allow**.
6. In a chat, select **+**, then **Connectors**, and turn `lod-energy` on.

On Team and Enterprise plans an owner adds the connector under **Organization settings**, then **Connectors**. See Anthropic's guide, [Get started with custom connectors using remote MCP](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp).

If your Claude Desktop version only supports local servers, use the [`mcp-remote` bridge](#clients-that-only-support-local-servers) below.

### Cursor

Add this to `~/.cursor/mcp.json`, or to `.cursor/mcp.json` in a project:

```json
{
  "mcpServers": {
    "lod-energy": {
      "url": "https://chat.duo.lod.io/mcp",
      "auth": { "CLIENT_ID": "cursor" }
    }
  }
}
```

Cursor opens a browser to sign in when you first use the server. The `auth` entry uses the client ID LōD registered for Cursor, so the consent screen marks it **Verified by LōD**. Without it Cursor registers itself and still works, but shows as not verified.

### VS Code

Add this to `.vscode/mcp.json` in your workspace, or to your user MCP configuration:

```json
{
  "servers": {
    "lod-energy": {
      "type": "http",
      "url": "https://chat.duo.lod.io/mcp",
      "oauth": { "clientId": "vscode" }
    }
  }
}
```

VS Code asks you to sign in when it starts the server. The `oauth` entry uses the client ID LōD registered for VS Code.

### Claude Code

```bash
claude mcp add --transport http --client-id claude-code lod-energy https://chat.duo.lod.io/mcp
```

Then run `/mcp` inside Claude Code to sign in.

### Clients that only support local servers

Wrap the remote server with [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```bash
npx -y mcp-remote https://chat.duo.lod.io/mcp
```

In a client that launches local (stdio) servers, such as the Claude Desktop config file `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "lod-energy": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://chat.duo.lod.io/mcp"]
    }
  }
}
```

### Check that it works

Ask: "Which electricity markets does LōD cover?" The assistant should call `list_energy_providers`. If the client shows no tools, disconnect and connect again, and approve the consent screen.

More prompts to try: https://docs.duo.lod.io/mcp/examples/

## License

[MIT](./LICENSE) © LōD Technologies Inc.
