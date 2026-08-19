---
status: Approved
date: 2026-08-18
deciders: dennislwm
---
Gate A: Pass (2026-08-19)

# User wants an MCP capability for finding LiteLLM config.yaml and Admin UI settings, backed by source code when docs don't cover a field

## Context and Problem Statement

A user managing a production LiteLLM Proxy needs to look up what a
`config.yaml` field or Admin UI setting does -- valid values, effects,
defaults -- while working. Because LiteLLM's config surface changes
faster than its prose docs, a lookup that trusts docs.litellm.ai alone
can silently return stale or missing information for load-bearing
production settings; the user needs a mechanism that also has a
citable, ground-truth fallback in LiteLLM's own repo. This capability's
data source is docs.litellm.ai and GitHub, not the LiteLLM Proxy's own
API -- distinct from `get_spend_logs`/`call_litellm`, which read live
gateway state.

## Decision Drivers

- https://docs.litellm.ai/docs/proxy/config_settings -- organizes
  `litellm_settings`, `general_settings`, `router_settings`, and
  `environment_variables` as reference tables (Name/Type/Description).
  Does not state it is auto-generated from a schema; no JSON Schema or
  canonical source-file citation appears on the page.
- GitHub code search across `BerriAI/litellm` for `"$schema"` /
  `config.yaml.schema` returned no results -- LiteLLM does not appear to
  publish a machine-readable JSON Schema for `config.yaml`. The only
  `schema.prisma` hits are database schema files
  (`litellm/proxy/schema.prisma`), unrelated to config.yaml validation.
- https://raw.githubusercontent.com/BerriAI/litellm/main/litellm/proxy/_types.py
  -- `class ConfigGeneralSettings(LiteLLMPydanticObjectBase)`, docstring
  "Documents all the fields supported by general_settings in
  config.yaml", ~80+ fields each carrying a Pydantic `Field(
  description=...)` (e.g. `database_url`, `store_model_in_db`,
  `alerting`, `health_check_interval`, `max_parallel_requests`). A
  citable, single canonical class for the `general_settings` sub-tree
  specifically -- `litellm_settings` and `router_settings` are governed
  by separate types (e.g. `litellm/types/router.py`), not this one.
- https://raw.githubusercontent.com/BerriAI/litellm/main/litellm/proxy/ui_crud_endpoints/proxy_setting_endpoints.py
  -- `UISettings`, `UIThemeConfig`, `MCPSemanticFilterSettings` Pydantic
  models with field descriptions, plus an explicit allowlist
  `ALLOWED_UI_SETTINGS_FIELDS: Final = {...}` gating which fields the
  Admin UI can persist. The canonical source-of-truth file for Admin UI
  settings, distinct from the config.yaml file above.
- https://github.com/awslabs/mcp/blob/main/src/aws-documentation-mcp-server/README.md
  -- precedent tool shape: `search_documentation` (official search API),
  `read_documentation` (fetch + convert to markdown), `read_sections`,
  `search_table` ("more efficient than read_sections for pages with
  hundreds of table rows -- returns matching rows as structured JSON"),
  `recommend`.
- **Correction, made post-Approval:** docs.litellm.ai's homepage HTML
  `docsearch:*` meta tags are leftover Docusaurus theme markers, not
  evidence of an Algolia backend -- confirmed by fetching the site's
  actual compiled JS bundle
  (`https://docs.litellm.ai/assets/js/main.54dde158.js`, 2.1MB): zero
  occurrences of `"algolia"`. The real search widget is
  `@inkeep/cxkit-docusaurus`, configured with a public client `apiKey`
  (`e66ce7c6493b2ab9cdf6183df9843cf56c71bf2dad26a97d`) found in the same
  bundle's `SearchBar`/`ChatButton` config objects -- no `appId`/
  `indexName` exist anywhere in the bundle because Algolia isn't in use.
  This corrects the original claim (below, struck for record) that
  blocked REQ-004's Stage 1: the blocker was chasing credentials for a
  search backend the site doesn't run.
- **Second correction, made post-Approval:** the Inkeep `apiKey` above
  was a second-order claim error, not just a first-order one -- the key
  is a real, correctly-identified client-side widget credential (the
  first-order claim), but per
  `https://github.com/BerriAI/litellm-docs/blob/main/docusaurus.config.js`,
  the search widget only activates when a separate, server-side
  `INKEEP_API_KEY` env var is set at build time; per
  `https://github.com/inkeep/quickstart-search-chat-api-graphql`,
  Inkeep's server-callable search API requires
  `INKEEP_ORGANIZATION_ID`/`INKEEP_INTEGRATION_ID`/`INKEEP_API_KEY`
  dashboard-issued credentials with no public/anonymous tier -- the
  scraped client key does not authorize server-side search calls, and
  this project has no path to LiteLLM's own server credential. Inkeep-
  backed search is not viable for Stage 1 at all.
- **Replacement mechanism found, confirmed keyless -- then revised again
  after GATE A caught a second-order-claim gap:**
  `https://docs.litellm.ai/llms-full.txt` was first proposed as Stage
  1's replacement (a static, unauthenticated full-text dump of the docs
  site). GATE A's newly-added second-order-claims check required
  verifying it actually CONTAINS the config-reference content Stage 1
  needs, not just that it exists and is keyless -- independent re-fetch
  (`curl`, exact grep, not a summarized fetch) found ~50,000 words, not
  the originally claimed ~100,000+, and zero occurrences of
  `database_url`/`store_model_in_db`/`max_parallel_requests`/
  `health_check_interval` (the exact fields this ADR's own original
  Decision Drivers cite from `ConfigGeneralSettings`). The file is
  release-notes/guide content, not the config reference page -- not
  viable as claimed. GATE A verdict: Revise.
- **Final mechanism: direct fetch of the known reference page, no
  search of any kind.** `docs.litellm.ai/docs/proxy/config_settings` --
  already cited and verified in this ADR's *original* Decision Drivers
  ("organizes `litellm_settings`, `general_settings`, `router_settings`,
  and `environment_variables` as reference tables") -- was independently
  re-verified to contain exact table rows for `database_url`,
  `store_model_in_db`, `max_parallel_requests`, and
  `health_check_interval` (quoted verbatim on re-fetch). The
  config-reference content is not scattered across the site needing
  full-text search at all -- it lives on one known page. Stage 1 becomes
  a direct `WebFetch` of that single URL, parsed for the requested
  field's table row. No search backend, no full-site dump, no
  credential, and no relevance-scoring problem (the page is small and
  the field name is matched directly against its own table).
  `https://github.com/BerriAI/litellm-docs` (separate, MIT-licensed,
  public repo, confirmed via README and a `docs/` directory listing,
  fetchable via `raw.githubusercontent.com` or a plain clone, no
  credential required) remains available as a secondary source if the
  live page's table format ever changes underneath this mechanism.
- ~~docs.litellm.ai's homepage HTML contains `docsearch` markers
  (confirmed via `curl | grep -io docsearch`) -- the site runs Algolia
  DocSearch, exposing a real full-text search backend a
  `search_config_docs` tool could call, mirroring the AWS precedent's
  `search_documentation`.~~ (Superseded by the correction above.)
- GitHub issues confirm real, recurring divergence between LiteLLM's
  documented/schema'd config behavior and actual runtime behavior --
  a class of failure neither docs nor source-code lookup alone can
  catch, since the field is correctly documented and typed in both
  places while still not working once deployed:
  https://github.com/BerriAI/litellm/issues/8919 (env-var substitution
  in `config.yaml` behaves differently than documented),
  https://github.com/BerriAI/litellm/issues/12855 (`retry_policy` in
  `config.yaml` is a valid, documented field that silently does not
  apply), https://github.com/BerriAI/litellm/issues/15239
  (`initialize(config=dict)` does not apply configuration as
  documented). GitHub's own REST Search API
  (https://docs.github.com/en/rest/search#search-issues-and-pull-requests)
  supports querying issues by keyword within a named repo
  (`repo:BerriAI/litellm <field-name>`), which a tool could call to
  surface these as a "known issues" annex alongside a field answer.
- Per docs.litellm.ai (WebSearch summary): `general_settings`,
  `router_settings`, `litellm_settings`, and `environment_variables` can
  also be set at runtime through the Admin UI and persisted to a
  `LiteLLM_Config` DB table when `store_model_in_db` is enabled, with the
  DB value winning over `config.yaml` on overlay -- this is gateway
  *state*, reachable via `call_litellm` (REQ-002), and out of scope for
  this decision.

## Considered Options

1. Mirror `aws-documentation-mcp-server`'s shape 1:1 against
   docs.litellm.ai (`search_config_docs`, `read_config_doc_section`,
   `search_config_table`) using the site's actual search backend
   (Inkeep, not Algolia -- see corrected Decision Driver above) and
   HTML-to-markdown fetch for read, with no code-fallback path.
2. A narrow structured-lookup tool against the two canonical repo files
   only (`lookup_config_field(name)` reads `ConfigGeneralSettings` in
   `_types.py` for `general_settings`, and `proxy_setting_endpoints.py`
   for Admin UI settings), skipping the docs site entirely.
3. Three-stage: docs.litellm.ai read first, code fallback second,
   GitHub Issues annex third (`search_config` directly fetches
   `docs.litellm.ai/docs/proxy/config_settings` -- one known reference
   page, no search API or full-site dump involved -- and parses the
   requested field's table row; on no/low-confidence match, falls back
   to reading the named canonical source file(s) per config sub-tree;
   independent of which of the first two stages answered, best-effort
   queries GitHub's Search API for open issues in `BerriAI/litellm`
   mentioning the field name, surfaced as a non-blocking "known issues"
   annex on the returned answer).

## Decision Outcome

Pending GATE B. Discover's recommendation, per this wiki's Design
consultations convention (label a winner, don't list neutrally): Option
3. Options 1 and 2 are genuine mechanisms but each fails a stated
requirement on its own -- Option 1 has no fallback when docs.litellm.ai
is silent or stale (the brief's hard requirement); Option 2 can't yet
cover all four config.yaml sub-trees (`litellm_settings`/
`router_settings` have no single canonical class identified). Option 3
is the only one of the three that satisfies the requirement as scoped.

Option 3's third stage (GitHub Issues annex) was added human-directed,
after GATE B's own comparison surfaced a real gap: neither docs nor
source lookup catches a field that is correctly documented and typed
while still not working at runtime (confirmed by three open LiteLLM
issues cited above). The annex does not fix this divergence -- it
surfaces known reports of it, so the tool stops confidently repeating a
claim users have already reported as false.

**Chosen: Option 3 (three-stage: docs search/read, source-code fallback,
GitHub Issues annex).** GATE B Accept, human-decided 2026-08-18.

## Consequences

**If Option 1 (docs-only, mirrors AWS precedent):** Reuses a real search
backend (Inkeep) instead of scraping; consistent with a comparable
shipping doc server. Fails the brief's hard requirement: a field absent
or stale on the docs site returns nothing, with no fallback to ground
truth.

**If Option 2 (source-only):** Ground-truth accuracy guaranteed --
source is definitionally current; no dependency on/mirroring an
external search API. Gap: `litellm_settings` and `router_settings` are
not centralized in one file the way `general_settings` is (router types
are scattered across `litellm/types/router.py` and other files) -- a
source-only tool needs per-sub-tree source targets, not one, and misses
doc prose explaining *why*/*when* to use a setting, which source
docstrings do not always carry.

**If Option 3 (docs-first, source-fallback, GitHub Issues annex):**
Satisfies the brief's fallback requirement directly; gets doc
prose/context when available and current, ground truth when not, and a
best-effort pointer to known runtime divergence the first two stages
structurally cannot detect (a field can be correctly documented and
typed while still not working once deployed -- confirmed by real,
currently-open LiteLLM issues, not a hypothetical). Cost: three request
paths to build and maintain instead of one; still needs a documented,
scoped list of fallback-target files per config sub-tree --
`general_settings` (`ConfigGeneralSettings`) and Admin UI settings
(`UISettings`/`ALLOWED_UI_SETTINGS_FIELDS`) have confirmed single-class
targets; `litellm_settings`/`router_settings` do not yet -- a future
GATE C implementation will need to either scope the fallback to
`general_settings` + Admin UI only, or do further discovery before
claiming full coverage. The Issues annex is best-effort and non-blocking
by design -- GitHub Search API keyword matching risks both false
positives (unrelated issues mentioning the field name in passing) and
false negatives (a relevant issue using different wording); it must never
gate or delay the primary docs/source answer, only supplement it.

**Stage 1 mechanism revised twice, post-Approval, GATE A re-run each
time:** the originally chosen Stage 1 (Inkeep-backed search) is not
viable -- see the second correction under Decision Drivers. A first
replacement (fetch `docs.litellm.ai/llms-full.txt` and search it
locally) was itself rejected at GATE A: independent re-fetch found the
file does not contain the config-reference content Stage 1 needs (see
Decision Drivers). **Final:** Stage 1 directly fetches one known page,
`docs.litellm.ai/docs/proxy/config_settings`, and parses the requested
field's table row -- no search API, no full-site dump, no credential.
Independently re-verified this page carries reference tables for all
four config.yaml sub-trees (`litellm_settings`, `general_settings`,
`router_settings`, `environment_variables`), not just `general_settings`.
Cost: depends on this one page's table format staying stable --
`litellm-docs` (the public source repo, see Decision Drivers) is the
named fallback if it ever changes underneath this mechanism. This is
strictly simpler than every prior candidate: one fetch, one known
target, no relevance-scoring problem to own.

**All options:** No JSON Schema exists to validate `config.yaml`
mechanically -- any option's "valid values" answer is read from
prose/docstrings, not machine-checked, so the tool's answers carry the
same staleness risk as the source they cite, just narrower in scope than
trusting docs.litellm.ai alone.

**Auth-model note (standing open question, not resolved here):** this
capability reads static doc/source content, not the LiteLLM Proxy's live
API -- it likely needs no LiteLLM API key at all, unlike
`get_spend_logs`/`call_litellm`. Flagged as evidence toward the standing
auth question, not a resolution.
