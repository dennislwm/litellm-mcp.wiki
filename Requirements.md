# Requirements

| ID | Description | Status | Notes |
|---|---|---|---|
| REQ-001 | MCP tools reach LiteLLM gateway state (cost tracking, guardrails, admin/routing) via HTTP calls to a separately-running LiteLLM Proxy's REST/OpenAPI endpoints, not by embedding `litellm` in-process | Done | First tool (`get_spend_logs`, GET `/spend/logs`) implemented per ADR-01's accepted option. GATE C: Revise (dependency duplication + README structure) then Pass -- see `litellm-mcp@loop-work` 9c68e04, 08eff9e |
| REQ-002 | Add one generic pass-through MCP tool (`call_litellm`) that reaches any LiteLLM Proxy REST endpoint by path/method/params, replacing the per-endpoint tool-vs-resource decision for future capabilities | Done | `call_litellm` implemented per ADR-02's accepted option (Option 3). GATE C: Revise (E501 line length) then Pass -- see `litellm-mcp@loop-work` b04489b, fb8f78a |
| REQ-003 | `CLAUDE.md`'s Wiki structure table is missing rows for `EvidenceLog.md`, `Rubric.md`, and `WrittenApplication.md`, despite these files existing and being used extensively in this wiki's loop | Done | Confirmed defect (discover, 2026-08-18); fixed by adding three rows to `CLAUDE.md`'s Wiki structure table, doc-only. GATE C: Pass -- see `litellm-mcp.wiki` commit (this tick). |
