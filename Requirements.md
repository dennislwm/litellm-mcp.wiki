# Requirements

| ID | Description | Status | Notes |
|---|---|---|---|
| REQ-001 | MCP tools reach LiteLLM gateway state (cost tracking, guardrails, admin/routing) via HTTP calls to a separately-running LiteLLM Proxy's REST/OpenAPI endpoints, not by embedding `litellm` in-process | Done | First tool (`get_spend_logs`, GET `/spend/logs`) implemented per ADR-01's accepted option. GATE C: Revise (dependency duplication + README structure) then Pass -- see `litellm-mcp@loop-work` 9c68e04, 08eff9e |
