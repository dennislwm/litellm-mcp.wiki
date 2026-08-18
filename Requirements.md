# Requirements

| ID | Description | Status | Notes |
|---|---|---|---|
| REQ-001 | MCP tools reach LiteLLM gateway state (cost tracking, guardrails, admin/routing) via HTTP calls to a separately-running LiteLLM Proxy's REST/OpenAPI endpoints, not by embedding `litellm` in-process | Open | Accepted option from ADR-01 |
