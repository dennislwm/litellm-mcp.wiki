---
status: Accepted
date: 2026-08-20
deciders: dennislwm
---

Gate A: Pass (2026-08-20)

# User wants to know whether, and how, an MCP client must authenticate before this MCP server executes a tool on its behalf

## Context and Problem Statement

`mcp = MCPServer("litellm-mcp")` (`app/server.py`) is instantiated with
no `auth`/`token_verifier` argument. Every tool
(`get_spend_logs`, `call_litellm`, `search_config`) is currently
reachable by any MCP client that can connect over the server's
transport, with no bearer-token check -- including the write-capable
`call_litellm(allow_write=True)` path, which ADR-04 gates at the
application level (rejecting non-GET methods) but not by caller
identity. This is standing open question (b) from this wiki's own
`loop.md`: whether/how the MCP server authenticates or authorizes its
own MCP clients. ADR-04 and ADR-05 both addressed a different
question -- which LiteLLM credential the MCP server itself uses toward
LiteLLM's API -- not this one.

**Reopened, not new:** this record was first proposed 2026-08-19,
GATE A Passed, then GATE B Deferred (`Deferred.md`) because
`TokenVerifier`/`OAuthAuthorizationServerProvider` are only wired into
`MCPServer` for `streamable-http` transport, and this project ran
stdio-only at the time -- deciding then would have been unexercisable.
ADR-07 (Accepted, REQ-009 Done) has since added a `streamable-http`
entry point, firing the "Add when" trigger. All Decision Drivers below
are carried forward from the original proposal, not re-derived.

## Decision Drivers

- `mcp/server/mcpserver/server.py:158,170,236-241` (installed
  `mcp==2.0.0`, per `Pipfile`) -- `MCPServer.__init__` takes
  `token_verifier: TokenVerifier | None = None` and
  `auth: AuthSettings | None = None`; raises `ValueError` if `auth` is
  set without one of `auth_server_provider`/`token_verifier`, and vice
  versa -- auth is opt-in and currently unset in this project.
- `mcp/server/auth/provider.py:123-127` -- `TokenVerifier(Protocol):
  async def verify_token(self, token: str) -> AccessToken | None`.
- `mcp/server/auth/provider.py:358-371` -- `ProviderTokenVerifier`
  docstring: "provided for backwards compatibility with existing
  auth_server_provider configurations. For new implementations using
  AS/RS separation, consider using the TokenVerifier protocol with a
  dedicated implementation like IntrospectionTokenVerifier." The SDK
  itself signals the Resource-Server-only shape as the newer/preferred
  one for a server that doesn't need to issue tokens.
- `mcp/server/auth/settings.py:15-42` -- `AuthSettings` requires
  `issuer_url`, `resource_server_url`; `client_registration_options`/
  `revocation_options` are only meaningful when acting as a full
  Authorization Server.
- `mcp/server/mcpserver/server.py:1125-1160` -- `if self.settings.auth:
  required_scopes = ...`; `if self._token_verifier:` adds
  `RequireAuthMiddleware`; `if auth_server_provider:` additionally
  mounts `create_auth_routes(...)` for `/authorize`, `/token`,
  `/register`, `/revoke`.
- https://docs.litellm.ai/docs/proxy/virtual_keys -- documents `GET
  /key/info` for retrieving spend/status for a key ("Get spend per:
  key -- via `/key/info`"; "You can get spend for a key by using the
  `/key/info` endpoint"), with a sample response containing fields
  like expiration and allowed models -- a plausible backing check for a
  `TokenVerifier.verify_token` implementation, reusing LiteLLM's own
  key system rather than introducing a separate identity store for MCP
  clients. (No single sentence on the page states this purpose in
  those words; the above paraphrases the endpoint's documented
  response shape, not a direct quote.)
- `app/server.py:1-9` -- confirms `mcp = MCPServer("litellm-mcp")` has
  no `auth`/`token_verifier` argument today; every tool is reachable by
  any connected client.
- Real-world precedent across four surveyed MCP servers: `aws-api-mcp-
  server` (this project's own ADR-02 architecture precedent) uses the
  Resource-Server-only shape (JWKS/JWT verification, no token
  issuance); the official `memory` reference server,
  `wklee610/litellm-mcp`, and `TETRA-2023/litellm-mcp` implement no
  client-facing auth at all.
- `mcp/server/mcpserver/server.py:1018-1025` (`run_stdio_async`) --
  confirmed no reference to `_token_verifier`/auth anywhere in the
  stdio path; auth is only ever enforced for `run_streamable_http_async`.
  Now that ADR-07/REQ-009 added a real `streamable-http` entry point
  (`app/server.py`'s `_run()`), this enforcement point genuinely
  exists.

## Considered Options

1. `TokenVerifier` protocol (Resource-Server-only mode) -- implement
   `verify_token(token) -> AccessToken | None`, wire it into
   `MCPServer(..., token_verifier=..., auth=AuthSettings(...))`. The
   MCP server verifies bearer tokens on incoming requests but does not
   issue them itself; a plausible backing implementation checks the
   token against LiteLLM's own `/key/info`, treating LiteLLM virtual
   keys as MCP bearer tokens.
2. `OAuthAuthorizationServerProvider` (combined AS+RS mode) -- the MCP
   server becomes a full OAuth authorization server: dynamic client
   registration, `/authorize`, `/token`, `/revoke` routes generated by
   `create_auth_routes`, on top of the same token-verification duty
   Option 1 covers. 9-method provider interface: `register_client`,
   `get_client`, `authorize`, `exchange_authorization_code`,
   `exchange_refresh_token`, `exchange_identity_assertion`,
   `load_authorization_code`, `load_refresh_token`,
   `load_access_token`, `revoke_token`.

## Decision Outcome

**Chosen: Option 1 (`TokenVerifier`, RS-only).** GATE B Accept,
human-decided 2026-08-20. Lighter mechanism, matches the SDK's own
recommendation for a server that doesn't issue tokens, and matches
every surveyed reference server that implements any client-facing auth
at all (`aws-api-mcp-server`; the other three implement none).

**Scope note, single-tenant only.** `verify_token` authenticates who is
calling per request but does not propagate that identity into which
LiteLLM credential the server then uses outbound -- today `app/server.py`
uses one process-wide `LITELLM_PROXY_API_KEY` (ADR-05) for every call
regardless of caller. For a single tenant this is a non-issue (the one
key already is that tenant's scope); across multiple tenants sharing one
running process, Option 1 as decided here verifies callers but does not
isolate them. This is the exact gap the pending multi-tenancy
`loop-inbox.md` brief exists to research -- not resolved by this ADR.

## Consequences

**If Option 1 (`TokenVerifier`, RS-only):** Closes standing question
(b) with the lighter mechanism -- no new routes to host
(`/authorize`/`/token`/`/register`/`/revoke`), no client-registration
lifecycle to maintain. Cost: still needs a concrete `verify_token`
implementation and a decision on what counts as a valid client
credential -- reusing LiteLLM's own virtual keys via `/key/info` is
plausible but unverified as a design (would need its own
implementation-time check, same as ADR-03/04/05's history of
Decision-Driver claims needing verification before code is written).
Ties client identity to LiteLLM's own key system, for better (no new
identity store) or worse (MCP client identity is not independently
managed from LiteLLM credentials).

**If Option 2 (`OAuthAuthorizationServerProvider`, full AS+RS):**
Gives this MCP server full control over client registration and token
issuance, independent of LiteLLM's own key system. Cost: significant
new surface (four new HTTP routes, a client-registration store, token
issuance/revocation logic) for a project whose stated scope is
exposing LiteLLM's gateway capabilities, not operating an OAuth
authorization server. The SDK's own docs frame this as the
backwards-compatible/heavier path, not the recommended one for a new
implementation that doesn't need to issue tokens.

**Standing auth question note:** This addresses standing question (b)
(MCP-client-facing auth) directly, distinct from ADR-04/05 which
addressed standing question (a) (which LiteLLM credential the MCP
server itself uses). Neither option here changes ADR-04's app-side
`allow_write` gate or ADR-05's `allowed_routes` scoping -- those remain
in effect regardless of which (if any) client-auth mechanism GATE B
accepts.
