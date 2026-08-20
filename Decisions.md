# Decisions

Index of Architectural Decision Records. Full records live in `decisions/`.

| ADR | Title | Status |
|---|---|---|
| [adr-01](decisions/adr-01-user-wants-mcp-tools-to-reach-litellm-gateway-state.md) | User wants MCP tools to reach LiteLLM gateway state | Accepted |
| [adr-02](decisions/adr-02-user-wants-litellm-capabilities-reachable-through-one-mcp-tool.md) | User wants LiteLLM capabilities reachable through one MCP tool | Accepted |
| [adr-03](decisions/adr-03-user-wants-config-docs-backed-by-source-fallback.md) | User wants an MCP capability for finding LiteLLM config.yaml and Admin UI settings, backed by source code when docs don't cover a field | Accepted |
| [adr-04](decisions/adr-04-user-wants-write-calls-distinguished-from-reads-in-call-litellm.md) | User wants LiteLLM Proxy write/destructive calls distinguished from read-only calls before an MCP client can invoke them through call_litellm | Accepted |
| [adr-05](decisions/adr-05-user-wants-litellm-credential-scoped-to-limit-blast-radius.md) | User wants the MCP server's own LiteLLM credential scoped to limit the blast radius of a compromised or misbehaving server, independent of ADR-04's app-side read/write gate | Accepted |
| [adr-06](decisions/adr-06-user-wants-mcp-clients-authenticated-before-tools-execute.md) | User wants to know whether, and how, an MCP client must authenticate before this MCP server executes a tool on its behalf | Accepted |
| [adr-08](decisions/adr-08-user-wants-each-mcp-clients-litellm-calls-scoped-to-its-own-credential.md) | User wants each MCP client's LiteLLM calls scoped to that client's own credential, not one shared across every connected client | Accepted |
| [adr-07](decisions/adr-07-user-wants-server-reachable-without-a-local-stdio-subprocess.md) | User wants this MCP server reachable by clients that cannot spawn it as a local stdio subprocess | Accepted |
