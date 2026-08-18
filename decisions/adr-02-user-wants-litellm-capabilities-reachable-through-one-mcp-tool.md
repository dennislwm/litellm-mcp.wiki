---
status: Accepted
date: 2026-08-18
deciders: dennislwm
---

# User wants LiteLLM capabilities reachable through one MCP tool

## Context and Problem Statement

ADR-01 settled *which side* of LiteLLM the wrapper talks to (proxy REST,
not in-process). REQ-001 then built the first tool (`get_spend_logs`) by
defaulting to `@mcp.tool()` without weighing it against the SDK's other
primitive, `@mcp.resource()`. The next-most-valuable capability per
LiteLLM's docs is guardrail visibility via `GET /guardrails/list`. Its
handler code carries no per-route license check and requires only a
valid proxy API key with no elevated scope -- but the docs page for this
exact workflow is badged "(Enterprise)" across two independent fetches,
and whether the router is gated at mount time (outside the handler
itself) was not established. Guardrail-list data is static, side-effect-free reference data
-- exactly the shape the MCP spec calls "application-driven," not
"model-controlled" -- so whether it should be a tool or a resource is a
real, undecided architectural question, not a foregone continuation of
REQ-001's precedent.

## Decision Drivers

- https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md
  -- shows both primitives side by side in the SDK's canonical 15-line
  example: `@mcp.tool() def add(a: int, b: int) -> int:` and
  `@mcp.resource("greeting://{name}") def greeting(name: str) -> str:`.
  Also states this SDK build targets "the 2026-07-28 MCP specification."
- https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2026-07-28/server/tools.mdx
  -- "Tools in MCP are designed to be **model-controlled**, meaning that
  the language model can discover and invoke tools automatically based on
  its contextual understanding and the user's prompts." (paraphrase
  confirmed via fetch tool, not hand-verified line-for-line against raw
  markdown -- flagging per this wiki's "verify before asserting" rule.)
- https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2026-07-28/server/resources.mdx
  -- "Resources in MCP are designed to be **application-driven**, with
  host applications determining how to incorporate context based on
  their needs." (same caveat as above.)
- https://docs.litellm.ai/docs/proxy/guardrails/quick_start -- "Call
  `/guardrails/list` to view available guardrails and the guardrail info
  (supported parameters, description, etc)" under "1. View Available
  Guardrails." This step sits nested under a heading badged "Expose to
  your users (Enterprise)" -- confirmed stable across two independent
  GATE A fetches, not a WebFetch fluke. The source-code check below
  narrows but does not close this: no per-handler license gate exists,
  but router-mount-time gating was not checked.
- https://raw.githubusercontent.com/BerriAI/litellm/main/litellm/proxy/guardrails/guardrail_endpoints.py
  -- the handler itself: `@router.get("/guardrails/list", tags=[
  "Guardrails"], dependencies=[Depends(user_api_key_auth)],
  response_model=ListGuardrailsResponse)`, `async def
  list_guardrails():`. No premium or enterprise license verification is
  present in this handler or elsewhere in the file's route list; it
  requires any valid proxy API key, with no check for specific
  authorization scopes or user roles. This does not, by itself, resolve
  the docs page's Enterprise badge -- gating could still happen at
  router-mount time (a wrapper/conditional `include_router` call)
  outside this file, which was not checked.
- https://raw.githubusercontent.com/awslabs/mcp/main/src/aws-api-mcp-server/README.md
  -- confirms `aws-api-mcp-server` exposes "a small fixed set of generic
  tools rather than one tool per AWS CLI command": `call_aws` (executes
  AWS CLI commands with validation and error handling),
  `suggest_aws_commands` (natural-language query to ranked candidate
  commands), and an experimental `get_execution_plan`. Tools only, no
  resources or prompts documented. This is a real, deployed precedent
  for a many-endpoints-one-tool architecture, distinct from both options
  above and from the auto-generated one-tool-per-endpoint pattern seen in
  other LiteLLM MCP projects surveyed separately (wklee610/litellm-mcp,
  TETRA-2023/litellm-mcp).

## Considered Options

1. Expose as an MCP **tool** (`get_guardrails`), mirroring REQ-001's
   `@mcp.tool()` pattern exactly (same file, same `_proxy_base()`/
   `_proxy_key()` auth wiring, same test shape).
2. Expose as an MCP **resource** (e.g. `guardrails://list`), using
   `@mcp.resource()` as shown in the SDK's own example.
3. Expose no endpoint-specific primitive at all -- add one generic
   pass-through tool (e.g. `call_litellm`) that wraps any LiteLLM Proxy
   REST endpoint by path/method/params, mirroring the architecture of
   AWS's own `aws-api-mcp-server` (`awslabs/mcp`), whose `call_aws` tool
   executes arbitrary AWS CLI commands through one generic tool rather
   than one MCP tool per AWS CLI command. `/guardrails/list` would be
   reached through this one tool, same as every other endpoint, with no
   endpoint-specific decision needed.

## Decision Outcome

**Chosen: Option 3 (generic pass-through tool, `call_litellm`).** GATE B
Accept, human-decided 2026-08-18. Title retitled from its original
instance-level framing ("which guardrails LiteLLM enforces") to
class-level scope, per this ADR's own Consequences flag and GATE A's
note that the title must match Option 3's actual scope before this
record advances further -- this ADR now decides the tool architecture
for every current and future read-only LiteLLM endpoint, not guardrails
specifically. `/guardrails/list` is the first endpoint reached through
`call_litellm`, not a dedicated tool.

## Consequences

**If Option 1 (tool):** Zero new pattern to invent -- same file
(`app/server.py`), same auth helpers, same test style as REQ-001. Lets
the calling LLM decide mid-conversation to check guardrails (e.g. before
recommending a request likely to get blocked). Per the spec text above,
tools imply the *model* actively decides to invoke -- arguably the wrong
primitive for static configuration data, and it sets every future
read-only LiteLLM endpoint (models list, key info, etc.) on the same
"default to tool" path without ever revisiting the choice.

**If Option 2 (resource):** Matches the spec's own "application-driven"
framing for reference data the *host* loads, not the model.
`@mcp.resource()` has zero precedent in this codebase -- REQ-001 never
touched it, so this would need a URI-scheme convention decided from
scratch (e.g. `guardrails://list`). Whether MCP client/host
resource-browsing UX is as mature as tool-calling UX was not researched
this tick -- flagging as unverified rather than asserting either way.

**If Option 3 (generic pass-through tool):** Retires the "one ADR per
endpoint" precedent this ADR is the first instance of -- every current
and future read-only LiteLLM capability (guardrails, spend, keys,
routing) becomes reachable through one tool, with no per-endpoint
tool-vs-resource decision needed. Matches a real, deployed precedent
(`aws-api-mcp-server`'s `call_aws`). Con: loses per-endpoint typed
parameters/return shapes that Options 1 and 2 both give for free (a
generic tool takes a path/method/params bag, not `start_date: str,
end_date: str`), pushing that structure into runtime validation instead
of the function signature. Also a bigger scope than this ADR's own
title ("which guardrails LiteLLM enforces") implies -- adopting it here
would mean this ADR is actually deciding the *architecture* for every
future endpoint, not just this one, which is a bigger decision than the
title frames.

**Standing auth question -- evidence surfaced, not resolved:**
`/guardrails/list`'s own auth dependency is `Depends(user_api_key_auth)`
with no check for specific authorization scopes or user roles -- any
authenticated caller can invoke this endpoint. This is evidence toward
open question (a): a per-tenant virtual key (not the shared master key)
is sufficient for at least this specific proxy call. This does not
generalize to every LiteLLM admin endpoint -- it is evidence for this
one endpoint only, not a resolution of the standing question.

**Correction, made post-Accepted (found while GATE A-reviewing ADR-04):**
this paragraph previously claimed "`/global/spend/reset` was noted in
ADR-01's evidence as master-key-only." ADR-01 contains no such claim --
verified by re-reading it in full. Struck rather than re-cited, since no
verified source for this specific endpoint's auth requirement has been
found; the paragraph's actual point (guardrails evidence doesn't
generalize) stands without it.

## Gate A Findings

**Round 1 (Revise):** The Context section and one Decision Driver
overstated the evidence -- claimed `/guardrails/list` was "confirmed
OSS-available (not Enterprise-gated)" and that the `guardrail_endpoints.py`
citation "resolves the ambiguity above at the source," when the actual
evidence supported only a narrower claim: two independent fetches of
`docs.litellm.ai/docs/proxy/guardrails/quick_start` confirmed this exact
workflow sits under a heading badged "Expose to your users (Enterprise)",
and whether the router is gated at mount time (outside the handler
itself) was never checked. Same failure class as ADR-01's history: a
claim stated more confidently than the cited evidence supports.

**Round 2 (Pass):** Both overstated claims rewritten to the verified,
narrower form: no per-route license check exists in the handler or
elsewhere in that file's route list, but the docs page still badges this
workflow Enterprise, and router-mount-time gating remains unverified. All
five Decision Drivers re-verified fresh (not inherited trust from round
1) -- the python-sdk README example, `tools.mdx`/`resources.mdx` spec
quotes, the guardrails quick-start Enterprise badge, and the
`guardrail_endpoints.py` handler code all confirmed accurate on
independent re-fetch. No new problems found; format/ponytail/methodology
clean.

**Disposition:** Two GATE A rounds, revise-once budget used. Round 2
passed. Status advances to GATE B.

## Gate C Findings

GATE C round 1 (Revise) on REQ-002's implementation (`call_litellm`)
found a blocking `make lint` E501 on both new function signatures'
shared parameter line. The same round's non-blocking notes: Duplication
-- `_get_spend_logs` and `_call_litellm` independently build the
identical Bearer-header/timeout/raise_for_status/`.json()` shape;
`_get_spend_logs` could become `_call_litellm("GET", "/spend/logs",
params={...})`, out of REQ-002's scope but worth a follow-up. README --
no update needed (README.md names no tool by name). Coverage: complete
(ADR-02's rejected Options 1/2 do not appear in `server.py`;
`/guardrails/list` is reachable and tested through `call_litellm`).
Simplicity: 2-3 (new public interface, but ADR-02's Considered Options
already record and weigh the credible alternatives). Idempotency: N/A
(synchronous HTTP passthrough, no persistent state written).

Round 2 (Pass) confirmed the mechanics-only fix (line-wrapping),
re-verified `make test`/`make check-pins` clean, and confirmed all
round-1 non-blocking notes unchanged. See `Requirements.md`'s REQ-002
row and `litellm-mcp@loop-work` commits `b04489b`, `fb8f78a`. Status
advances to Accepted.
