# LōD Duo MCP Server

Hosted [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server and REST API for North American electricity market data from [LōD Technologies](https://lod.io/grid-data).

## Endpoints

- **MCP Server (Streamable HTTP, OAuth 2.1):** `https://chat.duo.lod.io/mcp`
- **Documentation & API Reference:** https://docs.duo.lod.io/
- **OpenAPI Spec:** https://docs.duo.lod.io/openapi/energy-data.json
- **MCP Registry ID:** `io.lod/duo`
- **Glama Listing:** https://glama.ai/mcp/connectors/io.lod/duo

## Market Coverage

Real-time and historical electricity market data across 9 North American markets:

- **US:** ERCOT, PJM, MISO, SPP, CAISO, NYISO, ISO-NE
- **Canada:** IESO (Ontario), AESO (Alberta)

Includes nodal and zonal LMP / settlement point prices, system demand, generation fuel mix, battery energy storage (BESS), and forecasts.

## Connecting

Point any MCP-compatible client (Claude, Cursor, ChatGPT, VS Code, etc.) at:

```text
https://chat.duo.lod.io/mcp
```

Sign in with OAuth when prompted. A free plan is available.

For setup guides and REST API documentation, see https://docs.duo.lod.io/.
