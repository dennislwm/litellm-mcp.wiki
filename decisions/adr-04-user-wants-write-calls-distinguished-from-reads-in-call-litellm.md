---
status: Accepted
date: 2026-08-18
deciders: dennislwm
---

Gate A: Pass (2026-08-19)

# User wants LiteLLM Proxy write/destructive calls distinguished from read-only calls before an MCP client can invoke them through call_litellm

## Context and Problem Statement

`call_litellm` (REQ-002/ADR-02, Accepted) is a fully generic HTTP
pass-through. Its implementation
(`app/server.py:34-65`) confirms `_call_litellm(method, path, params,
json)` builds no allowlist, and the public `call_litellm` tool takes
`method: str, path: str` unconstrained. LiteLLM's own docs describe
`/key/generate` as an endpoint that mints new proxy credentials with
attached `models`, `max_budget`, `tpm_limit`/`rpm_limit` -- an MCP
client (or the LLM steering `call_litellm` mid-conversation) can already
create new spending-capable credentials through the one generic tool
ADR-02 already accepted,
with zero distinction from a read like `/spend/logs`. ADR-02's own
Decision Drivers/Consequences discuss tool-vs-resource shape, not
read/write scoping -- this is a real gap that ADR did not evaluate, and
direct evidence toward the standing auth question (b): whether the MCP
server authorizes what its own clients can do, independent of which
LiteLLM key it holds.

## Decision Drivers

- `app/server.py:34-65` (this repo) -- confirms `call_litellm` has no
  method/path allowlist today; any HTTP method against any proxy path
  is reachable through the one tool.
- https://docs.litellm.ai/docs/proxy/virtual_keys -- "Set a master_key,
  this is your Proxy Admin key - you can use this to create other
  keys"; virtual keys are scoped by `models`, `max_budget`,
  `tpm_limit`/`rpm_limit`, `duration`, and inherit management-route
  permissions from their owner -- a non-master virtual key can be
  structurally prevented from calling `/key/generate` or
  `/global/spend/reset` at all, independent of what the MCP tool layer
  permits.
- MCP Python SDK, `ToolAnnotations` class
  (`src/mcp-types/mcp_types/_types.py:1365-1401`) -- defines
  `read_only_hint`, `destructive_hint`, `idempotent_hint`,
  `open_world_hint`, each documented as a **hint**, not enforcement:
  "Clients should never make tool use decisions based on
  ToolAnnotations received from untrusted servers." The `tool()`
  decorator (`src/mcp/server/mcpserver/server.py`) accepts an
  `annotations: ToolAnnotations | None` kwarg.
- MCP spec, `docs/specification/2026-07-28/server/tools.mdx` -- clients
  "**SHOULD**: Prompt for user confirmation on sensitive operations"
  and "**MUST** consider tool annotations to be untrusted unless they
  come from trusted servers" -- annotation-based protection is
  advisory/client-dependent, not guaranteed.
## Considered Options

1. Server-side gating inside/around `call_litellm` -- restrict the
   generic tool to read-only methods by default (e.g. reject non-GET
   unless an explicit opt-in), or split write-capable calls into a
   separately named tool the calling LLM must deliberately select.
2. MCP `ToolAnnotations` hints -- annotate `call_litellm` with
   `destructive_hint=True`, `read_only_hint=False`,
   `open_world_hint=True` so MCP clients/hosts can surface a
   confirmation prompt.
3. Delegate to LiteLLM's own per-key permission model -- configure the
   MCP server's `LITELLM_PROXY_API_KEY` as a scoped virtual key
   (created via `/key/generate` with restricted `models`/`max_budget`/
   route access) rather than the shared master key, so an overreaching
   `call_litellm` call is limited at LiteLLM's side regardless of
   app-side gating.

## Decision Outcome

Pending GATE B. Recommendation, per this wiki's Design consultations
convention (label a winner, don't list neutrally): Option 1. This
ADR's own title requires calls distinguished *before* an MCP client can
invoke them -- enforcement, not just a hint. Option 2 is explicitly
non-enforcing per the SDK's own docstring (protection depends entirely
on which client is used). Option 3 doesn't actually distinguish write
from read calls at all -- it narrows a shared key's blast radius, which
is real operational hardening and evidence toward the standing auth
question, but doesn't satisfy this ADR's own stated problem on its own.
Option 1 is the only one giving a hard app-side guarantee independent of
client behavior or LiteLLM key scope. None of the three are mutually
exclusive -- Option 1 as the primary mechanism, with Option 2 as a cheap
complement and Option 3 as orthogonal operational hardening, is a
credible combination for GATE B to consider.

## Consequences

**If Option 1 (server-side gating):** The only option giving a hard
app-side guarantee, independent of client behavior or LiteLLM key
scope. Cost: duplicates policy LiteLLM may already enforce via key
scoping, and needs a maintained path/method list that could drift from
LiteLLM's actual endpoint surface as new proxy versions add routes.

**If Option 2 (ToolAnnotations hints):** Cheapest to add -- one
`annotations=` kwarg. Per the SDK's own docstring, this is explicitly
non-enforcing: real protection depends entirely on which MCP client is
used, and a client that ignores or doesn't support annotations gets no
protection at all.

**If Option 3 (scoped virtual key):** No new code -- pure
deployment/config choice. Only works if the operator actually
provisions a scoped key instead of the master key; doesn't stop a
scoped-but-still-too-broad key from being misused (e.g. a virtual key
scoped to allow `/key/generate` for a legitimate reason still lets
`call_litellm` mint new keys unattended).

**Standing auth question note:** This directly evidences open question
(b) (does the MCP server authorize its own clients) and touches (a) too
(Option 3 argues for provisioning a scoped virtual key, not the master
key, as the MCP server's own LiteLLM credential) -- reported as
evidence, not a resolution; this ADR does not decide the auth model
wholesale.
