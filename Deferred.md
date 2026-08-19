# Deferred

Detailed specs for deferred requirements/decisions; "Add when:" triggers.

## ADR-06 -- User wants to know whether, and how, an MCP client must authenticate before this MCP server executes a tool on its behalf

**Spec:** Choose between the MCP Python SDK's `TokenVerifier` protocol
(Resource-Server-only, lighter, matches the SDK's own recommended shape
for a server that doesn't issue tokens -- a plausible backing
implementation checks the presented token against LiteLLM's own
`/key/info`) and `OAuthAuthorizationServerProvider` (full AS+RS, this
server becomes a complete OAuth authorization server -- 9-method
provider interface: `register_client`, `get_client`, `authorize`,
`exchange_authorization_code`, `exchange_refresh_token`,
`exchange_identity_assertion`, `load_authorization_code`,
`load_refresh_token`, `load_access_token`, `revoke_token`).

Real-world precedent across four surveyed MCP servers: `aws-api-mcp-
server` (this project's own ADR-02 architecture precedent) uses the
Resource-Server-only shape (JWKS/JWT verification, no token issuance);
the official `memory` reference server, `wklee610/litellm-mcp`, and
`TETRA-2023/litellm-mcp` implement no client-facing auth at all.

**Why deferred, not decided now:** Both `token_verifier` and
`auth_server_provider` are wired into `MCPServer` only for
`streamable-http` transport (`run_streamable_http_async` -- confirmed
via the installed `mcp==2.0.0` source: `BearerAuthBackend`/
`RequireAuthMiddleware` are constructed there and nowhere else).
`run_stdio_async` never references either. This project's server
currently runs over stdio only (`README.md`: `pipenv run mcp dev
app/server.py`) -- under the transport this project actually uses
today, neither option has any enforcement point at all. Deciding
between them now would be speculative: unexercisable, untestable, no
way to verify either choice does anything.

**Add when:** This project implements `streamable-http` transport (or
otherwise exposes the server over a network boundary where an MCP
client's identity is meaningfully checkable). At that point, re-open
this as a fresh ADR -- the Decision Drivers/Considered Options/
Consequences reasoning above (the SDK's `TokenVerifier` recommendation,
the `aws-api-mcp-server` precedent, the LiteLLM `/key/info`-backed
`verify_token` idea, the 9-method cost of the full-AS alternative) is
still valid evidence to carry forward, not to re-derive from scratch.
