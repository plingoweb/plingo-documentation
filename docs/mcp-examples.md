# MCP request examples

Public endpoint (when enabled): `https://plingo.ro/mcp/`. Use a Streamable HTTP client that handles protocol negotiation, response content types, notifications and any session header. This is a message example, not a complete transport client.

Initialization request:

```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"example-client","version":"1.0"}}}
```

Use the returned protocol version. After initialization, send `notifications/initialized` and request `tools/list`. Do not guess supported tools.

```json
{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}
```

If `search_products` is advertised with the applicable schema, an example call is:

```json
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"search_products","arguments":{"query":"cană termo","max_price":100}}}
```

Use exact returned identifiers for further calls. No personal data, credentials or conversation history should be sent as search terms. Prices and stock are observations. See the [MCP specification](https://modelcontextprotocol.io/) for transport details.
