# Conventions

Code-level and implementation decisions; flat reference table.

| Choice | Reason |
|---|---|
| `MCPServer` (not `FastMCP`) from `mcp.server.mcpserver` | `mcp==2.0.0` renamed `FastMCP`->`MCPServer`, moving `mcp.server.fastmcp.*`->`mcp.server.mcpserver.*` with no alias or deprecation shim -- `FastMCP` isn't importable in this SDK version, so there was never a live choice to decide. |
