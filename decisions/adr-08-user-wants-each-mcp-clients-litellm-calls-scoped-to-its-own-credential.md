---
status: Accepted
date: 2026-08-20
deciders: dennislwm
---

Gate A: Pass (2026-08-20)

# User wants each MCP client's LiteLLM calls scoped to that client's own credential, not one shared across every connected client

## Context and Problem Statement

The MCP server now accepts multiple MCP clients concurrently over
`streamable-http` (ADR-07/REQ-009), and ADR-06's `LiteLLMKeyVerifier`
verifies each client's bearer token against LiteLLM's own `/key/info`
before any tool executes. But every verified caller still shares one
process-wide `LITELLM_PROXY_API_KEY` for the server's own outbound
calls to LiteLLM (`_proxy_key()`, `app/server.py`). ADR-06's Decision
Outcome named this gap explicitly and deferred it here: "Option 1 as
decided here verifies callers but does not isolate them." This is a
sharper instance of this project's standing open question (a) (which
LiteLLM credential the MCP server itself uses) -- no longer just "one
static key" vs. "one static scoped key" (ADR-05's frame), but
potentially "one outbound key per authenticated MCP client, selected
per request."

## Decision Drivers

- `app/server.py:17-18,28-42` -- `_proxy_key()` reads a single
  process-wide `os.environ["LITELLM_PROXY_API_KEY"]`;
  `LiteLLMKeyVerifier.verify_token` already treats the incoming MCP
  bearer token as a LiteLLM key by checking it against `GET
  /key/info` -- verification already proves the token is a usable
  LiteLLM credential, it just isn't reused outbound.
- `mcp/server/auth/middleware/auth_context.py:13-20` (installed
  `mcp==2.0.0`) -- `get_access_token() -> AccessToken | None`: "Get
  the access token from the current context... Returns: The access
  token if an authenticated user is available, None otherwise,"
  backed by a `contextvars.ContextVar` -- the concrete mechanism for
  reaching per-request caller identity from inside a tool handler.
- `mcp/server/auth/provider.py:52-59` -- `AccessToken(BaseModel)` has
  a `token: str` field (the raw bearer string), plus `client_id`,
  `scopes`, `subject`.
- https://docs.litellm.ai/docs/proxy/virtual_keys -- documents `GET
  /key/info?key=<user-key>` and per-key scoping (models, budget, rate
  limits) as LiteLLM's own mechanism for isolating individual
  callers' credentials from each other; also documents `/key/generate`
  accepting `models`, `duration`, `max_budget`, `tpm_limit`,
  `rpm_limit` per key (same endpoint cited in ADR-05's Decision
  Drivers), and states "Use teams, if you want keys to be owned by
  multiple people (e.g. for a production app)" -- LiteLLM's own key
  model already anticipates keys provisioned and owned separately
  from any one calling identity.

## Considered Options

1. **Per-request token forwarding** -- inside each tool, call
   `get_access_token()` to retrieve the current request's verified
   `AccessToken`, and use `AccessToken.token` (the raw bearer string)
   as the outbound `Authorization` header to LiteLLM instead of the
   static `LITELLM_PROXY_API_KEY` env var. No new credential store:
   the token ADR-06's `LiteLLMKeyVerifier` already confirmed is a
   valid LiteLLM key is the same token reused outbound.
2. **Server-side client-to-key mapping** -- maintain a lookup (keyed
   by `AccessToken.client_id` or `.subject`) to a provisioned LiteLLM
   virtual key, populated out-of-band (e.g. via `/key/generate` per
   tenant at onboarding), and look up the caller's own outbound key
   per request instead of forwarding the client's raw bearer token.
   Needed if the MCP-client-facing credential should NOT be identical
   to the LiteLLM-facing credential (independent rotation/revocation,
   or a future non-LiteLLM client auth scheme layered on top of
   ADR-06's `TokenVerifier`). LiteLLM's `/key/generate`/`/key/update`
   support a `metadata` field (confirmed:
   `{"models": [...], "metadata": {"user": "ishaan@berri.ai"}}`), so
   the tenant identifier could live as metadata on the key itself
   rather than a wholly separate store -- but this only covers the
   *write* side. The documented key-management endpoints
   (`/key/generate`, `/key/info`, `/key/update`, `/key/block`/
   `/key/unblock`) include no confirmed way to search/list keys BY a
   metadata value -- `/key/info` only looks up one already-known key.
   Without a verified reverse lookup, resolving "this caller's
   identity" to "the right outbound key" would still need a
   self-maintained index, not metadata alone.

## Decision Outcome

**Chosen: Option 1 (per-request token forwarding).** GATE B Accept,
human-decided 2026-08-20. Not status quo -- today every outbound call
(`_get_spend_logs`, `_call_litellm`, `LiteLLMKeyVerifier.verify_token`
itself) uses the static `LITELLM_PROXY_API_KEY` regardless of caller;
Option 1 replaces that with the caller's own forwarded key. This is
also this project's actual multi-tenancy answer, not a partial one:
each client's calls carry their own budget/rate-limit/`allowed_routes`
scoping (ADR-05's already-implemented mechanism) once the right key is
the one used outbound -- no new isolation infrastructure needed,
because LiteLLM's own per-key scoping does that work. Zero new state;
reuses ADR-06's existing verification step, and the token being
forwarded was already confirmed valid by that same verification.

Option 2's benefit shrinks to one narrow, currently nonexistent
scenario: a future MCP-facing credential that is *not* a LiteLLM key
(e.g. if ADR-06 is ever revisited toward the OAuth AS+RS alternative it
rejected). No mechanism in this project produces that today, and the
metadata write-side finding above doesn't resolve Option 2's
reverse-lookup gap -- its real cost remains a self-maintained store for
a benefit with no present trigger.

## Consequences

**If Option 1 (per-request token forwarding):** Closes the
single-tenant gap ADR-06 named, with no new credential store or
provisioning step. Cost: the MCP client's own LiteLLM key becomes the
literal credential used for every downstream LiteLLM call it triggers
-- any `allowed_routes`/budget/rate-limit scoping on that key (ADR-05's
mechanism) now applies per-client rather than to the server as a
whole, which is a behavior change from today's single shared key.
Tightly couples this decision to ADR-06's specific mechanism (MCP
bearer token literally is a LiteLLM key); would need rework if ADR-06
is ever revisited.

**If Option 2 (server-side client-to-key mapping):** Decouples MCP
client identity from the specific outbound LiteLLM credential, and
survives a future change to ADR-06's auth mechanism unchanged. Cost:
a new mapping store to provision, maintain, and rotate keys against --
significant new operational surface (who runs `/key/generate` per
tenant, where the mapping lives, how it's kept in sync) for a project
with no other stated need for a credential-provisioning workflow yet.

**Standing auth question note:** This ADR is a direct continuation of
standing question (a), sharpened by ADR-06 and ADR-07: the credential
question is no longer just "one static key" vs. "one static scoped
key" but potentially "one outbound key per authenticated MCP client."
Neither option here revisits ADR-06's client-facing verification
mechanism or ADR-05's `allowed_routes` scoping -- both remain in effect
regardless of which option GATE B accepts.
