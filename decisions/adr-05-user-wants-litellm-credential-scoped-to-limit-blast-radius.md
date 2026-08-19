---
status: Proposed
date: 2026-08-19
deciders: dennislwm
---

Gate A: Pass (2026-08-19)

# User wants the MCP server's own LiteLLM credential scoped to limit the blast radius of a compromised or misbehaving server, independent of ADR-04's app-side read/write gate

## Context and Problem Statement

ADR-04 (Accepted) settled what `call_litellm` itself is allowed to do
(Option 1, app-side `allow_write` gate). It left open a separate
question it explicitly flagged as "orthogonal operational hardening"
and evidence toward standing question (a): which LiteLLM credential the
MCP server authenticates to LiteLLM's own API with. Today that
credential is undecided in practice, and the repo's own README still
documents the master key as the running path
(`export LITELLM_PROXY_API_KEY=sk-1234`, LiteLLM's well-known default
master key -- `app/../README.md`), even though the same repo already
has tooling that scopes a *different* env var (`LITELLM_VIRTUAL_KEY`,
`local-proxy/.env.example`) via `make proxy-key-update`/
`make proxy-key-status` (`Makefile`, `make.sh`). That tooling is
disconnected from what the MCP server actually uses at runtime -- a
real gap, not hypothetical.

## Decision Drivers

- https://raw.githubusercontent.com/BerriAI/litellm-docs/main/docs/proxy/virtual_keys.md
  -- `/key/generate` and `/key/update` accept `models`, `duration`,
  `max_budget`, `tpm_limit`, `rpm_limit` (plus `temp_budget_increase`/
  `temp_budget_expiry` on update). Real running precedent, not
  hypothetical: this repo's own `make.sh`'s `proxy_key_update()`
  already calls `POST /key/update` with `max_budget: 5.00`,
  `budget_duration: "30d"`, `tpm_limit: 100000`, `rpm_limit: 60`,
  `models: ["gpt-4o-mini"]` against `LITELLM_VIRTUAL_KEY` -- and a
  sibling repo (`../litellm/podman-mac/`) has the same pattern working
  end-to-end.
- Same source -- "Set `allowed_routes` on the key; it is enforced for
  every role, including admin-owned keys." This is enforced
  server-side by LiteLLM itself, not by the MCP app, and applies even
  to an otherwise-admin-scoped key. This is exactly the mechanism that
  closes the gap ADR-04's Consequences already named for its own
  Option 3: "doesn't stop a scoped-but-still-too-broad key from being
  misused (e.g. a virtual key scoped to allow `/key/generate`...)."
  `allowed_routes` can outright deny `/key/generate`,
  `/global/spend/reset`, etc. at the LiteLLM layer, structurally,
  regardless of what `call_litellm`'s app-side gate permits.
- Same source -- documents `auto_rotate`, `rotation_interval` (e.g.
  `"30d"`, `"90d"`), and a `/key/{key}/regenerate` endpoint accepting
  `grace_period` (e.g. `"24h"`, `"2d"`, `"1w"`).
- https://docs.litellm.ai/docs/proxy/master_key_rotations -- distinguishes
  master-key rotation (`POST /key/regenerate` with old+new master key,
  re-encrypts stored models/credentials) from virtual keys, which "are
  stored hashed, not encrypted, so they keep working after either
  rotation" -- confirms virtual-key rotation is a separate, per-key
  lifecycle mechanism, not tied to master-key rotation.
- LiteLLM's own docs (cited in ADR-04) -- "Set a master_key, this is
  your Proxy Admin key." Currently what this repo's README documents
  as the running credential (`sk-1234`, LiteLLM's stock demo master
  key), despite `local-proxy` already having a working scoped-key path
  unused by the documented runtime instructions.

## Considered Options

1. Budget/rate/model caps on a scoped virtual key -- `max_budget`,
   `budget_duration`, `tpm_limit`, `rpm_limit`, `models` passed to
   `/key/generate` or `/key/update`. Caps financial/throughput damage
   from a compromised or runaway key; does not restrict which
   endpoints the key can call.
2. `allowed_routes` restriction -- restricts which proxy endpoints a
   key may call at all, independent of the app-side allowlist ADR-04
   already built. Structurally closes the gap ADR-04's own Consequences
   flagged for a scoped-but-still-too-broad key.
3. Key rotation -- `auto_rotate`/`rotation_interval`, or manual
   rotation via `/key/{key}/regenerate` with a `grace_period` for
   cutover. Bounds the exposure window of a leaked/long-lived
   credential over time; addresses neither budget nor endpoint scope,
   only credential lifetime.

None of the three are mutually exclusive -- each solves a distinct
problem (financial/throughput blast radius, endpoint blast radius,
exposure-window duration) and can be combined.

## Decision Outcome

Pending GATE B. Discover's evidence does not recommend adopting one
option to the exclusion of the others -- this candidate is scoped
strictly to surveying the credential-scoping mechanism space, per the
`RESEARCH:` brief that produced it, not to deciding adoption. All three
are genuine, LiteLLM-documented mechanisms; the master key is the
status quo and does not count toward the options minimum.

## Consequences

**If Option 1 (budget/rate/model caps):** Real, already-partially-wired
precedent in this repo (`make proxy-key-update`) and a sibling repo.
Cost: caps damage but does not prevent a scoped key from calling
sensitive management routes at all -- a capped key can still call
`/key/generate` until it hits its budget.

**If Option 2 (`allowed_routes`):** The only option that structurally
prevents a specific dangerous call (e.g. `/key/generate`) regardless of
budget remaining -- directly closes ADR-04's own named gap for Option
3. Cost: needs a maintained allowlist of routes this MCP server
actually needs, which could drift as `call_litellm`'s own reach grows
(same maintenance-drift risk ADR-04's Option 1 already accepted for its
own allowlist).

**If Option 3 (key rotation):** Reduces exposure window of a leaked
credential; does not reduce what that credential can do while valid.
Orthogonal to, and combinable with, both Options 1 and 2.

**Standing gap, not itself a Considered Option:** the repo's own
README currently documents the master key
(`LITELLM_PROXY_API_KEY=sk-1234`) as the running credential, while
`local-proxy/.env.example` and `make proxy-key-update`/
`proxy-key-status` already build and maintain a separate, scoped
`LITELLM_VIRTUAL_KEY` that the documented runtime path never
references. Whichever option(s) GATE B accepts, this disconnect needs
closing -- the scoping tooling already exists but isn't what the server
actually authenticates with.

**Standing auth question note:** This is evidence toward standing
question (a) (which LiteLLM credential the MCP server itself uses), not
a resolution -- GATE B may accept one, several, or none of these
options, and the question of MCP-client-facing auth (standing question
(b)) is unaffected either way.
