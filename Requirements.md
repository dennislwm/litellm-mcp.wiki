# Requirements

| ID | Description | Status | Notes |
|---|---|---|---|
| REQ-001 | MCP tools reach LiteLLM gateway state (cost tracking, guardrails, admin/routing) via HTTP calls to a separately-running LiteLLM Proxy's REST/OpenAPI endpoints, not by embedding `litellm` in-process | Done | First tool (`get_spend_logs`, GET `/spend/logs`) implemented per ADR-01's accepted option. GATE C: Revise (dependency duplication + README structure) then Pass -- see `litellm-mcp@loop-work` 9c68e04, 08eff9e |
| REQ-002 | Add one generic pass-through MCP tool (`call_litellm`) that reaches any LiteLLM Proxy REST endpoint by path/method/params, replacing the per-endpoint tool-vs-resource decision for future capabilities | Done | `call_litellm` implemented per ADR-02's accepted option (Option 3). GATE C: Revise (E501 line length) then Pass -- see `litellm-mcp@loop-work` b04489b, fb8f78a |
| REQ-003 | `CLAUDE.md`'s Wiki structure table is missing rows for `EvidenceLog.md`, `Rubric.md`, and `WrittenApplication.md`, despite these files existing and being used extensively in this wiki's loop | Done | Confirmed defect (discover, 2026-08-18); fixed by adding three rows to `CLAUDE.md`'s Wiki structure table, doc-only. GATE C: Pass -- see `litellm-mcp.wiki` commit (this tick). |
| REQ-004 | Add an MCP capability for finding LiteLLM config.yaml and Admin UI settings: docs search/read first, source-code fallback second (`ConfigGeneralSettings`/`UISettings`), GitHub Issues annex third (best-effort, non-blocking) | Open | Per ADR-03's accepted option (Option 3, three-stage), Stage 1 revised twice post-Approval (see ADR-03 Decision Drivers/Consequences). Unblocked: Stage 1 is now a direct fetch of `docs.litellm.ai/docs/proxy/config_settings` (one known page, no search API, no credential) -- independently verified to carry reference tables for all four config.yaml sub-trees (`litellm_settings`, `general_settings`, `router_settings`, `environment_variables`). GATE A: Pass (2026-08-19). Ready to implement. |
| REQ-005 | Gate `call_litellm` to reject non-GET methods against LiteLLM Proxy paths unless explicitly opted in, or split write-capable calls into a separately named tool | Done | `allow_write` opt-in gate implemented per ADR-04's accepted option (Option 1). GATE C: Reject (bundled unrelated local-proxy/Makefile work) then Pass on the isolated diff -- see `litellm-mcp@loop-work` 67eb9a9. |
| REQ-006 | Add `ToolAnnotations` hints (`destructive_hint=True`, `read_only_hint=False`, `open_world_hint=True`) to `call_litellm`, per ADR-04's Option 2 | Open | GATE C Coverage check on REQ-005 found ADR-04's Decision Outcome recommends Option 2 as a cheap complement to Option 1, but nothing tracked it -- filed to close that gap. Non-enforcing (client-dependent per the MCP spec), a defense-in-depth addition, not a substitute for REQ-005's server-side gate. |

## REQ-005 Gate C Findings

GATE C round 1: **Reject.** `app/server.py`/`tests/test_server.py`
(the `allow_write` opt-in gate + `WriteNotAllowedError`, per ADR-04
Option 1) pass cleanly on their own -- `make test` (4/4), `make lint`,
`make check-pins` all green, no ponytail issue. Reject is driven
entirely by unrelated material bundled into the same uncommitted diff
on `litellm-mcp@loop-work`, none of which traces to ADR-04 or any other
ADR/REQ:

- A new `local-proxy/` directory (Podman Compose stack: LiteLLM +
  Postgres + Redis, `config.yaml`, `.env.example`), a full
  `Makefile`/`make.sh` dispatcher-pattern rewrite, 7 new `proxy-*`
  Makefile targets, and a `Pipfile` `python_version` bump (`3.11` ->
  `3.14`) -- none decided via GATE A/B. Adapted from a *different*
  sibling repo's (`litellm`, not `litellm-mcp`) own `podman-mac/`
  sandbox config, not from anything this wiki proposed.
- Idempotency gap: `proxy_up`/`proxy_key_update` in `make.sh` write
  external persistent state (Podman volumes; a live LiteLLM virtual
  key's budget/rate-limit config) with no test proving a second run
  doesn't corrupt or duplicate.
- check-scaffold Makefile-targets gap: `proxy-init`, `proxy-down`,
  `proxy-status`, `proxy-logs`, `proxy-key-update`, `proxy-key-status`,
  `proxy-clean` all appear in `make help` output; only `proxy-up` is
  mentioned in `README.md`.
- check-scaffold README-structure gap (`README.md` touched this diff):
  the new sentence chains two sequential actions (copy
  `local-proxy/.env.example` to `.env`, then run `make proxy-up`) into
  one run-on parenthetical instead of a sub-list, and states the
  Podman prerequisite as prose rather than a `Requires: [link]` clause.
- Simplicity: 0 -- `local-proxy/` adds a new persistent-state shape and
  a new cross-module/external dependency (Podman Compose) with no
  alternative recorded in any ADR or in the diff.

ADR-04 stays `Approved`; REQ-005 stays `Open`. Next attempt should land
only the `server.py`/`tests/test_server.py` portion, and route the
local-proxy/Makefile/Python-version work through Discover -> Propose ->
GATE A/B as its own decision record.
