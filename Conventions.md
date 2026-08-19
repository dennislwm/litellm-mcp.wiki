# Conventions

Code-level and implementation decisions; flat reference table.

| Choice | Reason |
|---|---|
| `MCPServer` (not `FastMCP`) from `mcp.server.mcpserver` | `mcp==2.0.0` renamed `FastMCP`->`MCPServer`, moving `mcp.server.fastmcp.*`->`mcp.server.mcpserver.*` with no alias or deprecation shim -- `FastMCP` isn't importable in this SDK version, so there was never a live choice to decide. |
| Integration tests split by directory (`tests/integration/`), not pytest marker | No pytest config file exists in this repo (no `pytest.ini`/`pyproject.toml`/`conftest.py`); registering a custom marker cleanly needs one, which would be a new single-purpose file for one line. A directory needs no new config -- `pytest tests/ --ignore=tests/integration` and `pytest tests/integration/` reuse pytest's own path-selection. |
| `make test-integration` runs against an ephemeral, isolated proxy (`podman compose -p test`, port 4001, dummy secrets `sk-test-ephemeral`/`sk-test-dummy`), torn down with `--volumes` after every run | Keeps integration tests from touching the persistent dev proxy's real data (spend history, keys) and lets both run in parallel (different Compose project name + port). Dummy secrets are safe here because integration tests only exercise LiteLLM/MCP plumbing (`/spend/logs`, `/key/info`, etc.), never a real model completion call that would need a valid `OPENAI_API_KEY`. |
