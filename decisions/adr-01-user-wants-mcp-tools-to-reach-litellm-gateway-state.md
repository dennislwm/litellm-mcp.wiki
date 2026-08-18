---
status: Accepted
date: 2026-08-17
deciders: dennislwm
---

# User wants MCP tools to reach LiteLLM gateway state

## Context and Problem Statement

This project exposes LiteLLM's own gateway capabilities (cost tracking,
guardrails, load balancing) as MCP tools. The sibling code repo
(`litellm-mcp`) is still a bare scaffold -- its `Pipfile` has an empty
`[packages]` section, so no dependency choice has been made yet. LiteLLM
offers two structurally different ways for a wrapping application to
reach gateway state (cost data, guardrail hooks, routing), and this
choice determines every downstream dependency and tool implementation.
This is distinct from the MCP-server-facing transport question (stdio vs.
Streamable HTTP) and from the standing master-key-vs-virtual-key auth
question -- this decision is about which side of LiteLLM itself the
wrapper talks to.

## Decision Drivers

- https://docs.litellm.ai/docs/observability/custom_callback -- "You can
  create a custom callback class to precisely log events as they occur in
  litellm," registered via `litellm.callbacks = [customHandler]`. Cost is
  read as `cost = kwargs["response_cost"] # litellm calculates this for
  you` (also shown as `kwargs.get("response_cost", 0)`). The page does
  not explicitly state whether this works without a proxy -- it marks
  proxy-specific material separately ("For PROXY Go Here") and calls out
  "Proxy-only hooks" elsewhere on the same page (see next driver), which
  is evidence the non-hook callback path is not itself proxy-gated, but
  this is an inference from the page's structure, not a direct statement.
- https://docs.litellm.ai/docs/observability/custom_callback -- "Proxy-only
  hooks (only work with LiteLLM Proxy):" followed by a list including
  `async_post_call_success_hook` and `async_pre_call_hook` -- some
  guardrail/gateway behaviors are proxy-only, so in-process embedding does
  not give full guardrail coverage.
- https://docs.litellm.ai/docs/proxy/user_keys -- "These are selected
  examples. LiteLLM Proxy is OpenAI-Compatible, it works with any project
  that calls OpenAI. Just change the `base_url`, `api_key` and `model`."
- https://docs.litellm.ai/docs/providers/litellm_proxy#send-all-sdk-requests-to-litellm-proxy
  -- setting `litellm.use_litellm_proxy = True` (or the
  `USE_LITELLM_PROXY` env var, or a per-request `use_litellm_proxy=True`
  kwarg) routes an in-process `litellm.completion(...)` call through the
  proxy, using `LITELLM_PROXY_API_BASE` with `LITELLM_PROXY_API_KEY` for
  auth. So LiteLLM's own SDK, not only OpenAI-compatible clients, can
  reach the proxy. This means the SDK dependency for Option 1 is not
  necessarily replaced by a new HTTP client for Option 2; the same
  `litellm` package can plausibly serve both.
- https://docs.litellm.ai/docs/proxy/management_cli -- admin operations
  (keys, spend, teams/users) are exposed as REST endpoints documented via
  Swagger/OpenAPI, with the `litellm` CLI as a parallel documented
  consumer of the same surface.

## Considered Options

1. Embed `litellm` in-process (Python library, no separate proxy)
2. Call a separately-running LiteLLM Proxy server's REST/OpenAPI admin
   endpoints over HTTP

## Decision Outcome

**Chosen: Option 2 (call a separately-running LiteLLM Proxy server's
REST/OpenAPI admin endpoints over HTTP).** GATE B Accept, human-decided
2026-08-18. Rationale: this project's MCP tools are meant to communicate
solely with LiteLLM's own gateway state (cost tracking, guardrails,
routing/admin), not to reach LLM providers (e.g. AWS Bedrock) directly --
Option 1's in-process embedding would call providers directly, which is
outside this project's scope per the Context and Problem Statement above.
Option 2 also gives full access to every proxy-exposed feature, including
the proxy-only guardrail hooks Option 1 cannot reach.

## Consequences

**If Option 1 (embed in-process):** No separate LiteLLM Proxy deployment
required for the user to run this MCP server. However, per the cited
docs, some hooks (`async_post_call_success_hook`, `async_pre_call_hook`)
only function with the LiteLLM Proxy -- guardrail coverage would be
partial unless/until those specific tools fall back to Option 2 for that
subset. Sidesteps the master-key-vs-virtual-key auth question for the
in-process pieces, but does not fully dissolve it.

**If Option 2 (HTTP client to LiteLLM Proxy):** Full access to every
proxy-exposed admin/guardrail feature via its documented REST surface.
Requires the user to already have a LiteLLM Proxy instance deployed and
reachable. Per the corrected Decision Driver above, this does not
necessarily require a new HTTP client dependency -- the `litellm` SDK
itself can call the proxy, so the dependency delta versus Option 1 may
be smaller than "embed vs. add a new package" suggests; confirming the
exact `Pipfile` delta is implementation work, not something this ADR
can settle without picking an option first. Makes the auth question
(master key vs. virtual key) immediately load-bearing, since every call
needs a credential.

Either option leaves the master-key-vs-virtual-key and MCP-client-auth
questions open; this ADR does not resolve them.

## Gate A Findings

**Round 1 (Revise):** Decision Driver quoting
`docs.litellm.ai/docs/proxy/user_keys` as "LiteLLM Proxy is not a
proprietary SDK... LiteLLM doesn't provide its own SDK for calling the
proxy" was fabricated -- that text does not appear on the page, which in
fact shows the opposite (a LiteLLM SDK example alongside the
OpenAI-compatible one). A second Decision Driver (MCP SDK README opinion)
carried no URL and no verbatim quote. Both were corrected/removed.

**Round 2 (Revise):** The corrected Driver 3 still misattributed its
supporting code example -- the `extra_body={"metadata": {...}}` snippet
lives under the page's "OpenAI Python v1.0.0+" tab (an `openai.OpenAI(...)`
client), not the "LiteLLM Python SDK" tab, which instead only links out to
`docs/providers/litellm_proxy#send-all-sdk-requests-to-litellm-proxy`. The
verifier confirmed that linked page does show a genuine LiteLLM-SDK-to-
proxy mechanism (`litellm.use_litellm_proxy = True` /
`LITELLM_PROXY_API_BASE`), so the ADR's underlying conclusion is
directionally correct, but the citation offered as evidence was not the
right one.

**Round 3 (Revise, human-directed after the tick's revise budget was
spent):** Driver 3 was re-cited against
`docs/providers/litellm_proxy#send-all-sdk-requests-to-litellm-proxy`,
confirmed accurate. But re-verifying every driver from scratch (not
inheriting trust from prior rounds), GATE A caught a new problem: Driver
1 quoted `docs.litellm.ai/docs/observability/custom_callback` with
invented wording not present on the page ("...that can be imported and
registered directly", "without requiring a proxy") -- the underlying
claim was directionally true but the quotation marks asserted a verbatim
citation that did not exist in that form.

**Round 4 (Revise):** Driver 1 was rewritten to the page's actual wording
and Driver 3's one-word transcription slip ("it" mis-corrected to "and"
during the Round 3 fix) was caught and needed re-fixing. Re-verifying all
drivers again: Driver 3's quote still didn't match verbatim after the
attempted fix, and Driver 2's quoted string turned out to be a paraphrase
dressed as a verbatim quote, not previously flagged.

**Round 5 (Pass, human-directed):** Driver 3 re-cited with the full actual
sentence ("These are selected examples. LiteLLM Proxy is
OpenAI-Compatible, it works with any project that calls OpenAI...").
Driver 2 re-cited against the actual page heading ("Proxy-only hooks
(only work with LiteLLM Proxy):" followed by the hook list, not a
fabricated single sentence). GATE A independently re-verified all five
Decision Drivers from scratch this round, not only the two that were
fixed -- no new problems found.

**Disposition:** Five GATE A rounds total, each one independently
re-fetching every cited source page rather than trusting the prior
round's citations. Round 5 passed. Status advances to GATE B.

## Gate C Findings

GATE C round 1 (Revise) on REQ-001's implementation (`get_spend_logs`)
found an unnecessary direct `httpx` dependency duplicating `mcp`'s own
transitive `httpx2`, and a pre-existing README structure gap surfaced
by the diff touching that file. Round 2 (Pass) confirmed both fixed and
re-verified the full rubric from scratch. See `Requirements.md`'s
REQ-001 row and `litellm-mcp@loop-work` commits `9c68e04`, `08eff9e`.
Status advances to Accepted.
