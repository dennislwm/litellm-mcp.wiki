---
status: Approved
date: 2026-08-20
deciders: dennislwm
---

Gate A: Pass (2026-08-20)

# User wants this MCP server reachable by clients that cannot spawn it as a local stdio subprocess

## Context and Problem Statement

`app/server.py` has no `__main__` block and no explicit `mcp.run(...)`
call at all -- the server is only ever invoked via `pipenv run mcp dev
app/server.py`, the SDK's dev CLI wrapper, which runs stdio transport.
Any MCP client that cannot spawn this exact local subprocess (a remote
client, or a client on a different host from wherever this server and
the LiteLLM Proxy it talks to are deployed) cannot reach it today. This
is also `Deferred.md`'s own trigger for ADR-06 (MCP-client-facing
auth): both `TokenVerifier` and `OAuthAuthorizationServerProvider` are
wired into `MCPServer` only for network transport, never for stdio, so
that deferred decision stays unreachable until this gap closes.

## Decision Drivers

- `mcp/server/mcpserver/server.py:387-408` (installed `mcp==2.0.0`,
  confirmed by direct source inspection) -- `MCPServer.run()` accepts
  `transport: Literal["stdio", "sse", "streamable-http"] = "stdio"`,
  dispatching via `match transport` to `run_stdio_async` /
  `run_sse_async` / `run_streamable_http_async`.
- `mcp/server/mcpserver/server.py:371-385,407` -- `streamable-http`
  path accepts `host`, `port`, and related server-app options.
- `mcp/server/mcpserver/server.py:359-369,405` -- `sse` path accepts
  `host`, `port`, `sse_path`, `message_path`.
- https://modelcontextprotocol.io/specification/2025-06-18/basic/transports
  -- "The protocol currently defines two standard transport
  mechanisms for client-server communication: 1. stdio ... 2.
  Streamable HTTP." The Streamable HTTP section states: "This replaces
  the HTTP+SSE transport from protocol version 2024-11-05." The
  Backwards Compatibility section frames SSE only as a compatibility
  shim for old clients: "Servers wanting to support older clients
  should: Continue to host both the SSE and POST endpoints of the old
  transport, alongside the new 'MCP endpoint' defined for the
  Streamable HTTP transport." A separate, nested bullet on combining
  the two endpoints into one warns that doing so "may introduce
  unneeded complexity" -- the spec's own recommended backward-
  compatibility path is hosting both separately, not the combined
  approach it cautions against.
- https://github.com/awslabs/mcp/blob/main/src/aws-api-mcp-server/README.md
  (this project's own ADR-02 architecture precedent) -- "Valid options
  are `"stdio"` (default) for local communication or `"streamable-http"`
  for HTTP-based communication," toggled via `AWS_API_MCP_TRANSPORT`
  env var, `AWS_API_MCP_HOST`/`AWS_API_MCP_PORT` for host/port. No SSE
  option documented at all.
- `wklee610/litellm-mcp` and `TETRA-2023/litellm-mcp` (`CLAUDE.md`'s
  2026-08-18 reference-project survey, re-fetched and reconfirmed this
  session) -- both support
  stdio (default) and streamable-http via an env var toggle
  (`MCP_TRANSPORT`/`LITELLM_TRANSPORT`); neither documents SSE.

## Considered Options

1. `streamable-http` transport -- the current MCP spec's standard
   mechanism for network exposure, replacing the deprecated HTTP+SSE
   transport. Matches every real-world precedent surveyed (this
   project's own architecture precedent and both sibling litellm-mcp
   projects), all of which support it via a toggle defaulting to
   stdio.
2. `sse` transport -- the MCP spec's own deprecated legacy transport,
   kept in the SDK only for backwards compatibility with older
   clients. No surveyed precedent (`aws-api-mcp-server`,
   `wklee610/litellm-mcp`, `TETRA-2023/litellm-mcp`) implements it.

## Decision Outcome

**Chosen: Option 1 (`streamable-http`).** GATE B Accept, human-decided
2026-08-20. `streamable-http` is the option every real precedent
converges on and the option the MCP spec itself names as the
replacement for the legacy transport; `sse` exists in the SDK only as
a compatibility shim the spec explicitly discourages taking on unless
supporting old clients specifically. This candidate does not itself
decide MCP-client-facing auth -- adopting `streamable-http` fires
`Deferred.md`'s ADR-06 trigger once implemented, reopening that as a
fresh ADR, not settling it here.

## Consequences

**If Option 1 (`streamable-http`):** Matches the current MCP spec and
every real precedent surveyed. Cost: `app/server.py` needs a new
`__main__` entry point (none exists today, the server is only ever run
via the SDK's dev CLI wrapper), plus a host/port configuration
decision and (eventually, separately) resolving `Deferred.md`'s ADR-06
trigger for client-facing auth, since a network-reachable server with
no auth is a materially different risk profile than a local stdio
subprocess.

**If Option 2 (`sse`):** No real precedent adopts it; the spec itself
frames it as a compatibility shim for clients that predate
`streamable-http`, not a mechanism to adopt new. Cost: maintaining a
deprecated transport with no evidence this project has any client that
needs it.

**Standing auth question note:** Adopting either option changes the
Context that made `Deferred.md`'s ADR-06 trigger unreachable
(`TokenVerifier`/`OAuthAuthorizationServerProvider` are only wired for
non-stdio transports) -- this ADR's outcome should update that
Deferred entry's status once decided, but does not itself resolve
standing question (b).
