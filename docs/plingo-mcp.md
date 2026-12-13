# PlinGO MCP public interface guide

[PlinGO](https://plingo.ro/) is a Romanian price comparison service. Its public MCP endpoint is `https://plingo.ro/mcp/`, when the integration is enabled.

Use a compatible MCP client with Streamable HTTP support. Start with the protocol initialization handshake, then request `tools/list` and use the schemas returned by the service. Available tools can change: only call tools that the service actually advertises.

The public interface can expose product search (`search_products`), product details (`product_details`), comparisons (`compare_products`) and observed price history (`price_history`). Availability is controlled by the service. A missing tool or an unavailable endpoint must not be interpreted as permission to bypass restrictions.

Use the [Model Context Protocol documentation](https://modelcontextprotocol.io/) for the protocol itself. Check public product pages for current price and stock; results are observations, not purchase guarantees. This guide contains no application credentials or private implementation details.

## Request examples

See [MCP request examples](mcp-examples.md) for initialization, discovery and a sample search. Negotiate the version and use the advertised schemas.
