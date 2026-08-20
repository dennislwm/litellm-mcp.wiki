# Evidence Log

Mechanical, GATE-D/E-approved entries documenting how generative/agentic
AI (agents, gates, verdict trails) was used to deliver this project. Fed
into `WrittenApplication.md` by `editor` -- see `.claude/loop.md`.

---

## 2026-08-17 -- loop-signal -- discover/verifier subagents undispatchable (missing `description` frontmatter)

**Trigger:** Loop STOP (not a GATE cycle) -- both persisted subagents
this wiki's loop depends on, `.claude/agents/discover.md` and
`.claude/agents/verifier.md`, could not be dispatched. Every
`Agent(subagent_type: "discover"/"verifier", ...)` call returned `Agent
type 'discover' not found`, blocking any tick that needs Discover or
GATE A/C verification.

**Agents involved:** No loop agent ran a verdict here -- this was
infrastructure diagnosis performed directly in-session (Claude Code's
`/agents` custom-subagent wizard was found removed, so the registry
couldn't be inspected that way either).

**Investigation trail:**

1. Initial hypothesis: symlink / project-vs-global registry mismatch.
   Symlinked the two files into `~/.claude/agents/` under suffixed names
   (`discover-litellm-mcp.md`, `verifier-litellm-mcp.md`) and restarted
   the session. Did not fix dispatch. These two files are still sitting
   untracked in `~/.claude/agents/` as of this check -- an unresolved
   trace of the abandoned hypothesis, not yet cleaned up.
2. Root cause found by diff-comparing frontmatter against known-working
   global agents (`card-grader.md`, `loop-scaffold.md`,
   `make-framework.md`), all of which carry `name`/`description`/`color`.
   `discover.md` and `verifier.md` had `name`/`model`/`effort`/`tools`/
   `skills` but no `description` field. Confirmed against
   `loop-scaffold.md`'s own persisted-subagent generation spec (pre-fix):
   line ~644 listed `model`, `effort`, `tools`, `skills: ponytail` as the
   required frontmatter for a generated `agents/<verifier>.md` --
   `description` was absent. The `Agent` tool's `subagent_type` registry
   silently requires `description` to register a file at all.

**Correction made:**

- Wiki commit `77a844d`: added a `description:` line to both
  `.claude/agents/discover.md` and `.claude/agents/verifier.md`, pushed.
- Wired back to the generator: `claude-code` commit `4854233`, editing
  `~/Documents/GitHub/claude-code/.claude/agents/loop-scaffold.md` at two
  points: (a) generation-time instruction (~line 644) now lists
  `description` first among required frontmatter fields; (b) audit
  checklist's "Persisted subagents" row (~line 1064) checks for
  `description` explicitly. Pushed.

**Outstanding gap:** the two suffixed symlink files from the abandoned
hypothesis remain untracked and unremoved in `~/.claude/agents/`.

**GATE D verification note:** both commits independently confirmed by
direct diff read (`git show`), matching this entry's claims word-for-word
in substance. One claim ("the `/agents` wizard was found removed") could
not be independently verified but is non-load-bearing context, not a
fabrication.

**Rubric area supported:** Process/tooling reliability of the loop
mechanism itself (Setup/dispatch layer).

**Source refs:**

- `/Users/dennislee/Documents/GitHub/ibm-litellm-mcp.wiki` commit `77a844d`
- `/Users/dennislee/Documents/GitHub/claude-code` commit `4854233`
- `.claude/agents/discover.md` and `verifier.md` frontmatter
- `/Users/dennislee/.claude/agents/loop-scaffold.md` lines ~644, ~1064

---

## GATE A -- delivery-approach -- ADR-01 (User wants MCP tools to reach LiteLLM gateway state)

**Trigger:** GATE A revise-cap exhausted without Pass or Reject; record
stays `Proposed`, unresolved.

**Agents involved:** GATE A verifier (source-grounding checker,
re-fetched every cited page each round rather than inheriting trust from
the prior round's citations); ADR author/editor (drafted and revised
Decision Drivers and Considered Options across rounds).

**Full verdict trail:**

- **Round 1 -- Revise.** A Decision Driver quoting
  `docs.litellm.ai/docs/proxy/user_keys` as saying "LiteLLM doesn't
  provide its own SDK for calling the proxy" was fabricated -- that text
  is not on the page, and the page in fact shows the opposite (a LiteLLM
  SDK example alongside the OpenAI-compatible one). A second Driver (an
  MCP SDK README opinion) carried no URL and no verbatim quote. Both
  corrected/removed.
- **Round 2 -- Revise.** The corrected Driver 3 still misattributed its
  supporting code example: the `extra_body={"metadata": {...}}` snippet
  belongs to the page's "OpenAI Python v1.0.0+" tab, not the "LiteLLM
  Python SDK" tab it was cited under. Verifier confirmed the linked
  follow-on page does show a genuine LiteLLM-SDK-to-proxy mechanism, so
  the underlying conclusion was directionally correct even though the
  cited evidence was the wrong source.
- **Round 3 -- Revise** (human-directed after the tick's revise budget
  was already spent). Driver 3 was re-cited against the correct page and
  confirmed accurate. But GATE A re-verified every driver from scratch
  rather than trusting Rounds 1-2, and caught a new problem: Driver 1
  quoted `docs/observability/custom_callback` with invented wording not
  on the page -- the underlying claim was directionally true, but the
  quotation marks asserted a verbatim citation that did not exist in that
  form.
- **Round 4 -- Revise.** Driver 1 was rewritten to the page's actual
  wording. A one-word transcription slip in Driver 3 introduced during
  the Round 3 fix ("it" mis-corrected to "and") was caught and needed
  re-fixing. Re-verifying all drivers again turned up two more problems
  in the same pass: Driver 3's quote still didn't match verbatim even
  after the attempted fix, and Driver 2's quoted string turned out to be
  a paraphrase dressed up as a verbatim quote -- not previously flagged
  in any earlier round.
- **Disposition:** four rounds total, revise-cap exhausted with no Pass
  or Reject. Status remains `Proposed`, held at GATE A, not advanced to
  GATE B.

**Expected tradeoffs per option (ADR-01 `## Consequences`, as drafted
going into this GATE A cycle):**

- **Option 1 -- embed `litellm` in-process:** No separate LiteLLM Proxy
  deployment required for the user to run this MCP server. However, per
  the cited docs, some hooks (`async_post_call_success_hook`,
  `async_pre_call_hook`) only function with the LiteLLM Proxy --
  guardrail coverage would be partial unless/until those specific tools
  fall back to Option 2 for that subset. Sidesteps the
  master-key-vs-virtual-key auth question for the in-process pieces, but
  does not fully dissolve it.
- **Option 2 -- HTTP client to a separately-running LiteLLM Proxy:** Full
  access to every proxy-exposed admin/guardrail feature via its
  documented REST surface. Requires the user to already have a LiteLLM
  Proxy instance deployed and reachable. Per a corrected Decision Driver,
  this does not necessarily require a new HTTP client dependency -- the
  `litellm` SDK itself can call the proxy, so the dependency delta versus
  Option 1 may be smaller than "embed vs. add a new package" suggests;
  confirming the exact `Pipfile` delta is implementation work the ADR
  does not settle without picking an option first. Makes the auth
  question (master key vs. virtual key) immediately load-bearing, since
  every call needs a credential.
- **Both options:** leave the master-key-vs-virtual-key and
  MCP-client-auth questions open; the ADR does not resolve either of
  them.

**Correction made:** ADR-01's `## Gate A Findings` section was extended
from 2 documented rounds to 4. No change to `status: Proposed` or
Decision Outcome.

**Source refs:** `decisions/adr-01-user-wants-mcp-tools-to-reach-litellm-gateway-state.md`
(`## Gate A Findings`, all four rounds and Disposition line; `##
Consequences`, both option paragraphs and the closing "Either option..."
line).

**Rubric area supported:** Area 5 (risk/ethics -- source-fabrication risk
caught and corrected across four independent verification rounds). Also
Area 1 (deliverable/work product -- the ADR itself) and Area 4 (use of
methods/best practices).

---

## GATE C -- deliverable -- REQ-001 (`get_spend_logs`, ADR-01)

**Trigger:** GATE C cycle closed Pass on REQ-001's implementation
(`litellm-mcp@loop-work` `9c68e04` -> `08eff9e`), which followed ADR-01's
GATE A cycle closing Pass on round 5 and GATE B accepting Option 2
(2026-08-18, per ADR-01 frontmatter/Decision Outcome). `Requirements.md`'s
REQ-001 row moved to `Done`.

**Agents involved:** ADR author/editor and GATE A verifier (source-grounding
checker, re-fetched every cited LiteLLM docs page independently each
round rather than inheriting trust from the prior round) for the ADR-01
cycle; the implementer and GATE C reviewer for the REQ-001 build.

**Pre-hoc expected tradeoffs (ADR-01 `## Consequences`, Option 2 --
chosen):** "Full access to every proxy-exposed admin/guardrail feature via
its documented REST surface. Requires the user to already have a LiteLLM
Proxy instance deployed and reachable... this does not necessarily
require a new HTTP client dependency -- the `litellm` SDK itself can call
the proxy, so the dependency delta versus Option 1 may be smaller than
'embed vs. add a new package' suggests; confirming the exact `Pipfile`
delta is implementation work, not something this ADR can settle without
picking an option first. Makes the auth question (master key vs. virtual
key) immediately load-bearing, since every call needs a credential."

**Full verdict trail:**

- **ADR-01 GATE A, Rounds 1-4 -- Revise (x4).** See the standing
  `## GATE A -- delivery-approach -- ADR-01` entry above for the four
  caught citation-fabrication rounds (the fabricated `user_keys` quote,
  the misattributed `extra_body` tab, the invented `custom_callback`
  wording, and the Round 4 transcription slip plus Driver 2
  paraphrase-as-verbatim) -- not restated here to avoid duplicating that
  entry.
- **Round 5 -- Pass, human-directed.** Driver 3 re-cited with the full
  actual sentence ("These are selected examples. LiteLLM Proxy is
  OpenAI-Compatible, it works with any project that calls OpenAI...").
  Driver 2 re-cited against the actual page heading ("Proxy-only hooks
  (only work with LiteLLM Proxy):" followed by the hook list, not a
  fabricated single sentence). GATE A independently re-verified all five
  Decision Drivers from scratch this round, not only the two just fixed
  -- no new problems found. ADR-01 status advanced to `Approved` (GATE B).
- **GATE C, Round 1 -- Revise.** Implementation of REQ-001's first tool
  (`get_spend_logs`, commit `9c68e04`) added a direct `httpx==0.28.1` pin
  in `Pipfile` alongside `mcp = {version = "==2.0.0", extras = ["cli"]}`,
  duplicating an equivalent HTTP client (`httpx2`) `mcp` already installs
  transitively -- a real dependency-duplication defect, not a citation
  error. GATE C also surfaced a pre-existing README structure gap on the
  same diff (no Workflow-overview-near-top / Maintainer-setup-at-end
  split).
- **GATE C, Round 2 -- Pass.** Commit `08eff9e` dropped the direct
  `httpx` pin from `Pipfile`, switched `app/server.py`'s import and call
  site from `httpx` to `httpx2` (the transitive dependency `mcp==2.0.0`
  already provides), and restructured `README.md` into a `## Workflow`
  section near the top plus a `## Maintainer setup` section at the end.
  GATE C re-verified the full rubric from scratch and confirmed both
  fixes. ADR-01 status advanced to `Accepted`; REQ-001 moved to `Done`.

**Correction made:**

- `decisions/adr-01-user-wants-mcp-tools-to-reach-litellm-gateway-state.md`:
  Rounds 1-4 corrections already recorded in the standing GATE A entry
  above; `## Gate A Findings` and `## Gate C Findings` sections added
  recording the full trail including this cycle's Round 5/GATE C material.
- `litellm-mcp@loop-work` `08eff9e`: removed the redundant `httpx` pin
  from `Pipfile` and `Pipfile.lock`, changed `app/server.py`'s `import
  httpx` / `httpx.get(...)` to `import httpx2` / `httpx2.get(...)`, and
  restructured `README.md` per the wiki's README-structure check.

**Rubric area supported:** Primarily area 5 (discussion of risks or
ethical concerns, and how they were addressed) -- four distinct
AI-citation failure modes, detailed in the standing GATE A entry, were
each independently caught by GATE A's from-scratch re-verification before
the ADR reached Approved, none shipped. Also supports area 1 (deliverables
that support the solution -- REQ-001's working tool) and area 4 (use of
methods/best practices -- the ponytail-rung-5 dependency-reuse fix and
README-structure check GATE C applied).

**Source refs:**

- `decisions/adr-01-user-wants-mcp-tools-to-reach-litellm-gateway-state.md`
  (`## Gate A Findings`, `## Gate C Findings`, `## Consequences`)
- `Requirements.md` REQ-001 row
- `litellm-mcp@loop-work` commits `9c68e04`, `08eff9e`
- `EvidenceLog.md` standing entry `## GATE A -- delivery-approach --
  ADR-01 (User wants MCP tools to reach LiteLLM gateway state)` (line 74)
  for Rounds 1-4 detail

---

## GATE A + GATE B -- delivery-approach -- ADR-02 (User wants LiteLLM capabilities reachable through one MCP tool)

**Trigger:** GATE A cycle closed Pass, followed by GATE B closing Accept
on the same record -- first entry drafted under this wiki's revised rule
that Writer/GATE D/GATE E wait for GATE B to actually close before
dispatching, rather than running in parallel with GATE B. This entry
covers both gates for one closed cycle, per that revised sequencing.

**Agents involved:** discover subagent (produced the original
candidate); GATE A verifier (source-grounding checker, re-verified all
five Decision Drivers from scratch each round rather than inheriting
round-1 trust); ADR author/editor (drafted and revised Context, Decision
Drivers, Considered Options across rounds); human operator (separately
requested research into other LiteLLM MCP GitHub projects and AWS's
`aws-api-mcp-server`, which surfaced the mechanism GATE B ultimately
chose); human decider (GATE B Accept, 2026-08-18).

**Discover's original coverage -- a gap, not a footnote:** discover's
original candidate for this ADR contained only two options -- expose
`GET /guardrails/list` as an MCP **tool** (`get_guardrails`) or as an MCP
**resource** (`guardrails://list`) -- framed as a tool-vs-resource
primitive choice inherited from REQ-001's precedent. It never considered
a generic pass-through-tool mechanism at all. GATE A passed this
2-option record in round 2 (per `## Gate A Findings`, round 2 covers
only rewording two overstated evidence claims about the Enterprise-gating
status of `/guardrails/list` -- it says nothing about a third option or
an AWS precedent). Option 3, the generic `call_litellm` pass-through
tool modeled on `aws-api-mcp-server`'s `call_aws`, was added mid-cycle
only because the human operator separately asked for research into other
LiteLLM MCP projects on GitHub and AWS's CLI-wrapping MCP server.
Discover itself never surfaced this mechanism, in either its original
run or otherwise -- it took an operator-directed research request outside
discover's own pass to bring in the option GATE B ultimately Accepted.
The eventual 3-option ADR should not read as if all three were on the
table from the start of the cycle; two were, the third arrived because
the human asked a question discover hadn't.

**Full verdict trail (source: `## Gate A Findings`):**

- **Round 1 -- Revise.** The Context section and one Decision Driver
  overstated the evidence -- claimed `/guardrails/list` was "confirmed
  OSS-available (not Enterprise-gated)" and that the
  `guardrail_endpoints.py` citation "resolves the ambiguity above at the
  source," when the actual evidence supported only a narrower claim: two
  independent fetches of `docs.litellm.ai/docs/proxy/guardrails/quick_start`
  confirmed this exact workflow sits under a heading badged "Expose to
  your users (Enterprise)", and whether the router is gated at mount
  time (outside the handler itself) was never checked. Same failure
  class as ADR-01's history: a claim stated more confidently than the
  cited evidence supports.
- **Round 2 -- Pass.** Both overstated claims rewritten to the verified,
  narrower form: no per-route license check exists in the handler or
  elsewhere in that file's route list, but the docs page still badges
  this workflow Enterprise, and router-mount-time gating remains
  unverified. All five Decision Drivers re-verified fresh (not inherited
  trust from round 1) -- the python-sdk README example,
  `tools.mdx`/`resources.mdx` spec quotes, the guardrails quick-start
  Enterprise badge, and the `guardrail_endpoints.py` handler code all
  confirmed accurate on independent re-fetch. No new problems found;
  format/ponytail/methodology clean. (At this point the record still
  carried only discover's original 2 options -- Option 3 and its
  supporting AWS Decision Driver are absent from both rounds' findings
  text.)
- **Disposition:** Two GATE A rounds, revise-once budget used. Round 2
  passed. Status advances to GATE B.

**GATE B outcome (source: `## Decision Outcome`, verbatim):** "**Chosen:
Option 3 (generic pass-through tool, `call_litellm`).** GATE B Accept,
human-decided 2026-08-18. Title retitled from its original
instance-level framing ('which guardrails LiteLLM enforces') to
class-level scope, per this ADR's own Consequences flag and GATE A's
note that the title must match Option 3's actual scope before this
record advances further -- this ADR now decides the tool architecture
for every current and future read-only LiteLLM endpoint, not guardrails
specifically. `/guardrails/list` is the first endpoint reached through
`call_litellm`, not a dedicated tool." The retitle to "User wants
LiteLLM capabilities reachable through one MCP tool" happened as part of
this same GATE B decision, per this text, not as a separate step -- and
reflects Option 3's broader scope, which discover's original
instance-level (guardrails-specific) 2-option framing would never have
required.

**Pre-hoc expected tradeoffs per option (ADR-02 `## Consequences`, as
drafted going into GATE B):**

- **Option 1 (tool, `get_guardrails`):** "Zero new pattern to invent --
  same file (`app/server.py`), same auth helpers, same test style as
  REQ-001... Per the spec text above, tools imply the *model* actively
  decides to invoke -- arguably the wrong primitive for static
  configuration data, and it sets every future read-only LiteLLM
  endpoint (models list, key info, etc.) on the same 'default to tool'
  path without ever revisiting the choice."
- **Option 2 (resource, `guardrails://list`):** "Matches the spec's own
  'application-driven' framing for reference data the *host* loads, not
  the model. `@mcp.resource()` has zero precedent in this codebase...
  this would need a URI-scheme convention decided from scratch...
  Whether MCP client/host resource-browsing UX is as mature as
  tool-calling UX was not researched this tick -- flagging as unverified
  rather than asserting either way."
- **Option 3 (generic pass-through tool, chosen -- the option missing
  from discover's original candidate):** "Retires the 'one ADR per
  endpoint' precedent this ADR is the first instance of -- every current
  and future read-only LiteLLM capability (guardrails, spend, keys,
  routing) becomes reachable through one tool, with no per-endpoint
  tool-vs-resource decision needed. Matches a real, deployed precedent
  (`aws-api-mcp-server`'s `call_aws`). Con: loses per-endpoint typed
  parameters/return shapes that Options 1 and 2 both give for free...
  Also a bigger scope than this ADR's own title... implies -- adopting
  it here would mean this ADR is actually deciding the *architecture*
  for every future endpoint, not just this one, which is a bigger
  decision than the title frames."
- **Standing auth question, evidence surfaced but not resolved:**
  "`/guardrails/list`'s own auth dependency is `Depends(user_api_key_auth)`
  with no check for specific authorization scopes or user roles..."

**Downstream consequence:** `Requirements.md` REQ-002 filed as a direct
result -- generic `call_litellm` tool, status `Open` at filing time.

**Loop-mechanism note:** this is the first cycle drafted under the
revised dispatch rule where Writer/GATE D/GATE E hold until GATE B's
actual answer is known, rather than starting on GATE A's Pass alone --
relevant here because GATE A's Pass (Round 2) was not the final word on
scope: GATE B's Accept is what fixed the option and the ADR's title. It
is also the first entry drafted under the writer instruction to name a
discover coverage gap explicitly rather than presenting the eventual
full option set as if it were there from the start.

**Correction made:** ADR-02 retitled from "which guardrails LiteLLM
enforces" to "User wants LiteLLM capabilities reachable through one MCP
tool" as part of GATE B's Accept decision; `status:` frontmatter set to
`Approved` (later `Accepted` at GATE C, see next entry). Separately, and
not itself a gate correction: discover's own candidate-generation step
for this ADR undercovered the option space -- the two-option
tool-vs-resource framing it produced omitted the generic pass-through
mechanism entirely, and that gap was closed by an operator-directed
research request, not by discover revisiting its own work.

**Rubric area supported:** Area 5 (risk/ethics -- an overstated
AI-drafted claim caught by GATE A, and a discover-coverage gap caught
and disclosed rather than silently absorbed). Also Area 4 (use of
methods/best practices -- GATE A's from-scratch re-verification each
round) and Area 1 (deliverable/work product -- the ADR and the REQ-002
it produced).

**Source refs:** `decisions/adr-02-user-wants-litellm-capabilities-reachable-through-one-mcp-tool.md`
(`## Gate A Findings`, `## Decision Outcome`, `## Considered Options`,
`## Consequences`); `Requirements.md` REQ-002 row; `Decisions.md` adr-02
index row.

---

## GATE A + GATE B -- delivery-approach -- ADR-03 (User wants an MCP capability for finding LiteLLM config.yaml and Admin UI settings, backed by source code when docs don't cover a field)

**Trigger:** GATE A cycle closed Pass, followed by GATE B closing Accept
on the same record -- per this wiki's revised rule that Writer/GATE
D/GATE E wait for GATE B to actually close before dispatching. This
entry covers both gates for one closed cycle.

**Agents involved:** discover subagent (produced the original
candidate); GATE A verifier (source-grounding checker); ADR
author/editor (drafted Context, Decision Drivers, Considered Options,
Consequences); human operator (separately directed research into
GitHub Issues for real config divergence, which surfaced the mechanism
Option 3's third stage adds); human decider (GATE B Accept, 2026-08-18).

**Grounding gap, stated honestly:** unlike ADR-01 and ADR-02,
`decisions/adr-03-user-wants-config-docs-backed-by-source-fallback.md`
carries no `## Gate A Findings` section recording a round-by-round
verdict trail. The only evidence this entry can cite for GATE A is that
the record reached `status: Approved` in its own frontmatter and that
its Decision Outcome section states "GATE B Accept, human-decided
2026-08-18" -- both consistent with GATE A having passed clean with no
Revise cycle to append. This entry does not assert a specific round
count because the ADR file itself does not record one.

**Discover's original coverage -- what was present, what was added
mid-cycle:** The ADR's Considered Options section lists three options:
(1) mirror `aws-documentation-mcp-server`'s docs-only shape with no
code fallback, (2) a narrow source-only lookup against
`ConfigGeneralSettings`/`proxy_setting_endpoints.py`, (3) the
three-stage docs-first/source-fallback/GitHub-Issues-annex design GATE
B chose. Per the ADR's Decision Outcome section (verbatim): "Option 3's
third stage (GitHub Issues annex) was added human-directed, after GATE
B's own comparison surfaced a real gap: neither docs nor source lookup
catches a field that is correctly documented and typed while still not
working at runtime." Discover's original candidate for Option 3 was two
stages (docs search/read, source-code fallback) -- the GitHub Issues
annex was not part of discover's own proposal; it arrived via
operator-directed research turning up `BerriAI/litellm#8919`, `#12855`,
`#15239`.

**GATE A verdict:** Pass -- confirmed only by the ADR's `Approved`
status and Decision Outcome text; no in-file Revise history exists to
cite.

**GATE B outcome (verbatim):** "**Chosen: Option 3 (three-stage: docs
search/read, source-code fallback, GitHub Issues annex).** GATE B
Accept, human-decided 2026-08-18." Discover's stated rationale: Option
1 "has no fallback when docs.litellm.ai is silent or stale (the
brief's hard requirement)"; Option 2 "can't yet cover all four
config.yaml sub-trees (`litellm_settings`/`router_settings` have no
single canonical class identified)"; "Option 3 is the only one of the
three that satisfies the requirement as scoped."

**Pre-hoc expected tradeoffs per option (ADR-03 `## Consequences`, as
drafted going into GATE B):**

- **Option 1 (docs-only):** "Reuses a real search backend (Algolia)
  instead of scraping... Fails the brief's hard requirement: a field
  absent or stale on the docs site returns nothing, with no fallback to
  ground truth."
- **Option 2 (source-only):** "Ground-truth accuracy guaranteed... Gap:
  `litellm_settings` and `router_settings` are not centralized in one
  file the way `general_settings` is... a source-only tool needs
  per-sub-tree source targets, not one, and misses doc prose explaining
  *why*/*when* to use a setting."
- **Option 3 (chosen):** "Satisfies the brief's fallback requirement
  directly; gets doc prose/context when available and current, ground
  truth when not, and a best-effort pointer to known runtime divergence
  the first two stages structurally cannot detect... The Issues annex
  is best-effort and non-blocking by design... it must never gate or
  delay the primary docs/source answer, only supplement it."
- **All options:** "No JSON Schema exists to validate `config.yaml`
  mechanically -- any option's 'valid values' answer is read from
  prose/docstrings, not machine-checked."
- **Standing auth question, evidence surfaced but not resolved:** "this
  capability reads static doc/source content, not the LiteLLM Proxy's
  live API -- it likely needs no LiteLLM API key at all... Flagged as
  evidence toward the standing auth question, not a resolution."

**Downstream consequence:** `Requirements.md` REQ-004 filed as a direct
result -- docs search/read first, source-code fallback second, GitHub
Issues annex third, status `Open`, with the unresolved
`litellm_settings`/`router_settings` scoping gap carried forward in
Notes.

**Process/tooling-reliability note:** during this ADR's GATE A review,
a `WebFetch` to `docs.github.com` executed (the Decision Drivers cite
`https://docs.github.com/en/rest/search#search-issues-and-pull-requests`
as the GitHub Search API reference) without matching this wiki's
`.claude/settings.json` allow-list, which lists only `docs.litellm.ai`,
`github.com`, and `raw.githubusercontent.com` as permitted `WebFetch`
domains. Same category as this log's existing loop-signal entries: a
permission-scope gap the loop's own tooling surfaced.

**Correction made:** none to the ADR's content -- GATE A passed clean
with no recorded Revise cycle. The one gap surfaced was process/tooling
(the `docs.github.com` permission mismatch above), not a content
correction to the record itself.

**Rubric area supported:** Area 1 (deliverable/work product -- the ADR
and the REQ-004 it produced). Also Area 5 (risk/ethics -- the
GitHub-issues-sourced runtime-divergence gap the annex addresses, and
the discover-coverage gap disclosed rather than absorbed) and Area 4
(use of methods/best practices -- citing real, currently-open upstream
issues rather than a hypothetical failure mode).

**Source refs:** `decisions/adr-03-user-wants-config-docs-backed-by-source-fallback.md`
(`## Context and Problem Statement`, `## Decision Drivers`, `##
Considered Options`, `## Decision Outcome`, `## Consequences`);
`Requirements.md` REQ-004 row; `Decisions.md` adr-03 index row;
`.claude/settings.json` (`permissions.allow` WebFetch domain list).

---

## loop-signal -- Implement STOP on REQ-004 (ADR-03 Stage 1 blocker)

**Trigger:** Autonomous `/loop` dynamic-pacing tick, dispatch rung (a)
(Approved decision record -> implement). ADR-03
(`decisions/adr-03-user-wants-config-docs-backed-by-source-fallback.md`)
was `Approved` (Option 3: docs search/read via Algolia, source-code
fallback, GitHub Issues annex) with REQ-004 filed against it. Implement
began on REQ-004, Stage 1 (Algolia-backed doc search against
docs.litellm.ai).

**What happened:** Stage 1 requires docs.litellm.ai's DocSearch
`appId`/`apiKey`/`indexName` to call Algolia. A direct `curl` of
https://docs.litellm.ai/ returned only `docsearch:language`/
`docsearch:docusaurus_tag` meta tags in the static HTML -- no DocSearch
credentials. Per REQ-004's Notes, the actual config is "likely compiled
into a JS bundle," which is further discovery work not yet done. This is
a genuine implementation-time blocker on the ADR's specified mechanism,
not a design flaw surfaced during GATE B review.

**Loop-mechanism decision:** `loop.md`'s Implement step branches on
whether a human is actively steering the pivot in the moment. This tick
judged no human was present/steering (an autonomous dynamic-pacing
tick) and took the first branch: leave ADR-03 `Approved` unedited, STOP,
surface the blocker rather than guessing at credentials or silently
swapping to a different Stage-1 mechanism. Confirmed: ADR-03's
frontmatter status is still `Approved`, unchanged by this tick.

**Correction/artifact produced:** REQ-004's Notes cell in
`Requirements.md` (status remains `Open`) gained a `blocked: cannot fix
-- ...` marker documenting the exact blocker and explicitly recording
that no human was steering this tick's implementation choice.

**Verdict trail:** No gate ran this tick -- this is a pre-gate
Implement-phase STOP, not a GATE A/B/C verdict.

**Source refs:** `Requirements.md` REQ-004 row; `decisions/adr-03-user-wants-config-docs-backed-by-source-fallback.md`
(frontmatter `status: Approved`, Consequences section for Option 3's
known cost/scope gaps); `.claude/loop.md` Implement step.

**Rubric.md coverage:** This supports the evaluation area concerned with
the loop correctly distinguishing an implementation detail to solve
autonomously from a mechanism-level blocker requiring human input --
evidence the STOP boundary fired as designed rather than the loop
guessing at unavailable credentials or quietly substituting an
unreviewed mechanism.

**Note on discover coverage:** Not applicable here -- ADR-03's option
set (three genuine mechanisms) was unchanged this tick; the blocker is
an implementation-time discovery gap within the already-approved Option
3, not a late-added or reframed option.

---

## loop-signal -- Implement STOP on REQ-004 (ADR-03 Stage 1 blocker, second occurrence)

**Trigger:** Implement (`loop.md` step 5), on REQ-004 against ADR-03
(`status: Approved`, Option 3: docs search/read, source-code fallback,
GitHub Issues annex). Before writing code for Stage 1, verified the
Inkeep search API's actual contract per this wiki's `CLAUDE.md` rule
against asserting a cited API's capability from a name or prior claim
alone.

**What happened:** ADR-03's Decision Drivers cite a public Inkeep client
`apiKey` scraped from LiteLLM's compiled JS bundle as evidence Stage 1
has a callable search backend. Verification found Inkeep's documented
server-callable search surface (the AI API at
`docs.inkeep.com/cloud/ai-api/chat-completions-api`, or a GraphQL API at
`api.inkeep.com/graphql`) requires its own `INKEEP_API_KEY`/
`INKEEP_ORGANIZATION_ID`/`INKEEP_INTEGRATION_ID` provisioned through
Inkeep's own dashboard -- a server-side credential distinct in kind from
the public client-side widget key embedded for the Docusaurus SearchBar
component. No documentation confirms the widget key authorizes
server-to-server search calls, and this project has no path to LiteLLM's
own Inkeep server credential -- it belongs to LiteLLM's account, not
this project's.

**Loop-mechanism decision:** Per `loop.md` step 5's pivot rule, no human
was actively steering this implementation choice at STOP time, so ADR-03
stays `Approved` unedited, REQ-004 is marked `blocked: cannot fix --
<reason>` in `Requirements.md`, and this is surfaced to a human rather
than improvising a new Stage-1 mechanism.

**Pattern flag:** Second time ADR-03's docs/search assertions needed
correction after Approval. First: the Algolia/Inkeep misattribution
fixed in commit `8858beb` ("site runs Inkeep, not Algolia; public apiKey
found in the compiled bundle. Unblocks REQ-004"). Second (this entry):
the Inkeep `apiKey` that commit treated as unblocking Stage 1 is a
client-side widget credential, not a server-callable search credential.
Both share one root cause -- approving a Decision Driver's search-backend
claim from a scraped artifact (HTML meta tags, then a bundle-embedded
API key) without confirming the backend's documented auth model first.
Worth a process note (e.g. a GATE A/B check requiring any cited
third-party API's auth model be verified against its own docs before a
Decision Driver treats a scraped credential as evidence of a usable
backend), not just a one-off fix to this ADR.

**Correction/artifact produced:** REQ-004's Notes cell in
`Requirements.md` carries the `blocked: cannot fix -- ...` marker
documenting Inkeep's actual auth model and that this project has no path
to LiteLLM's server-side Inkeep credential. ADR-03's frontmatter status
remains `Approved`, unchanged by this tick.

**Verdict trail:** No gate ran this tick -- this is a pre-gate
Implement-phase STOP, same category as the prior REQ-004 STOP entry
above. That prior STOP was a credential-discovery gap (DocSearch creds
absent from static HTML); this STOP is a distinct, deeper gap -- the
backend identified as the fix for that first STOP itself turns out not
to expose the auth model Stage 1 needs.

**GATE D verification note:** all claims independently re-checked
against `Requirements.md`, ADR-03's file, `loop.md` step 5, commit
`8858beb`'s message, and the prior REQ-004 entry -- all traced exactly.
The core external claim (Inkeep's search/chat API requires its own
server-side key distinct from a Docusaurus widget's public client-side
key) was independently re-fetched and confirmed against Inkeep's own
docs. Two non-blocking notes: `docs.inkeep.com` is not yet in
`.claude/settings.json`'s `WebFetch` allow-list (same gap pattern as the
`docs.github.com` note in the ADR-03 GATE A entry above); "RAG format"
is a slightly richer gloss than directly confirmed but does not affect
the load-bearing claim.

**Source refs:** `Requirements.md` REQ-004 row (`blocked:` marker);
`decisions/adr-03-user-wants-config-docs-backed-by-source-fallback.md`
(frontmatter `status: Approved`; `## Decision Drivers` Inkeep `apiKey`
claim); `.claude/loop.md` step 5 (Implement, pivot rule); commit
`8858beb`; the prior `## loop-signal -- Implement STOP on REQ-004
(ADR-03 Stage 1 blocker)` entry above.

**Rubric.md coverage:** Area 5 (risk/ethics) -- a caught-before-shipped
case where an ADR's own Decision Driver treated a scraped public API key
as evidence of a usable backend without confirming the backend's actual
auth model, caught before any code was written. Also supports the area
concerned with the loop correctly distinguishing an implementation-time
blocker requiring human input from a detail it can resolve
autonomously.

**Note on discover coverage:** Not applicable -- ADR-03's three-option
set is unchanged this tick; this is an implementation-time verification
gap within the already-Approved Option 3, not a late-added or reframed
option.

---

## GATE A -- delivery-approach -- ADR-03 revision cycle (Stage 1 mechanism, post-Approval, unblocking REQ-004)

**Trigger:** Human directed a revision of the already-`Approved` ADR-03,
using GATE B's existing "Edit -> apply changes, re-run GATE A" branch
rather than a new Discover/Propose cycle -- correctly scoped as a record
revision of an already-approved decision, not new discovery. This entry
covers the resulting GATE A cycle that closed Pass and unblocked
REQ-004, following the two prior `loop-signal` STOP entries above that
documented the Inkeep credential blocker being found (commit history:
Algolia->Inkeep misattribution fixed in `8858beb`; Inkeep
client-key-vs-server-credential gap documented in the STOP entries).

**Agents involved:** human operator (directed the revision, chose the
Edit branch over a new cycle); ADR author/editor (drafted each
revision); GATE A verifier (dispatched against the record, independently
re-verifying cited artifacts rather than trusting the prior draft's
summary).

**Mid-cycle process change, exercised immediately:** in this same
session, `.claude/loop.md`'s GATE A step (`## 3. GATE A`) was tightened
with a new check, quoted verbatim: "A first-order claim states what a
cited artifact IS (a key exists, a file contains X). A second-order
claim states what that artifact MEANS -- that it
'unblocks'/'resolves'/'enables' whatever it's cited for. Any section of
the record... making a second-order claim must verify it against the
artifact's own documented contract before Pass -- a first-order claim
being accurate does not make the second-order claim built on it true.
This check re-fires on any post-Approval correction to the record too: a
correction is new evidence, not a rewording exempt from GATE A." This
was not a theoretical addition -- it was exercised for real against the
first Stage 1 replacement drafted after it was written.

**Verdict trail, stated at the granularity the ADR text itself
supports:** ADR-03 carries no `## Gate A Findings` section (unlike
ADR-01/ADR-02), and its text contains exactly one explicit "GATE A
verdict: Revise." line. Two Stage 1 revisions happened this cycle
(per ADR-03 `## Consequences`, verbatim: "Stage 1 mechanism revised
twice, post-Approval, GATE A re-run each time"), and the file records
one explicit Revise and a final Pass:

- **Revise (explicitly recorded).** The first proposed replacement --
  fetch and locally search `https://docs.litellm.ai/llms-full.txt`,
  cited as "a static, unauthenticated full-text dump" and "confirmed
  keyless" -- was checked under the new second-order-claims rule: the
  file's existence and keyless-ness (first-order claims) were true, but
  the second-order claim built on them, that it is a usable Stage 1
  answer source, was not independently verified before being asserted.
  Independent re-fetch of the file directly (not a summarized fetch)
  found ~50,000 words, not the originally claimed ~100,000+, and zero
  occurrences of
  `database_url`/`store_model_in_db`/`max_parallel_requests`/
  `health_check_interval` -- the exact fields ADR-03's own *original*,
  pre-session Decision Drivers cite from `ConfigGeneralSettings`. Per
  the ADR (`## Decision Drivers`, verbatim): "The file is
  release-notes/guide content, not the config reference page." Recorded
  verdict: "GATE A verdict: Revise."
- **Getting to Pass.** The record was reworked to its final Stage 1: a
  direct fetch of one already-cited, already-verified page,
  `docs.litellm.ai/docs/proxy/config_settings` -- independently
  re-verified via `WebFetch` this session to carry exact table rows for
  `database_url`, `store_model_in_db`, `max_parallel_requests`, and
  `health_check_interval`, and to cover all four config.yaml sub-trees
  (`litellm_settings`, `general_settings`, `router_settings`,
  `environment_variables`), not just `general_settings`. As part of
  reaching that final state, the `## Consequences` section's stale
  description of the by-then-superseded `llms-full.txt` mechanism was
  also brought in line with the updated Considered Options/Decision
  Drivers, with `llms-full.txt` reframed to explicit past tense as the
  rejected intermediate step -- this consistency fix is real but is not
  recorded in the ADR text as its own separately labeled GATE A round;
  it is folded into getting the record to Pass, not a distinct verdicted
  round.
- **Pass.** `Gate A: Pass (2026-08-19)` appended directly below ADR-03's
  frontmatter -- the first ADR in this wiki to carry this marker under
  the newly tightened rule.

**Outcome (as of GATE A close, updated to current state):** Per GATE
B's Edit rule (Pass -> Approved), ADR-03 stayed `status: Approved`
(already its status; the Edit branch does not change status again on
Pass). At GATE A close, `Requirements.md` REQ-004 was updated from
`blocked: cannot fix -- ...` to describe the final Stage 1 mechanism and
cite `GATE A: Pass (2026-08-19)`. Requirements.md's current state shows
REQ-004 has since moved further, to `Done`: the `search_config` tool was
implemented and passed GATE C (Revise -- missing ponytail marker on
Stage 2's regex scrape -- then Pass, commits `741b07c`/`22b1550`, per
the REQ-004 row's own Notes cell). That implementation outcome belongs
to a separate GATE C `deliverable` entry, not this one, which is scoped
to the GATE A revision-and-regate cycle.

**Pattern across ADR-03's full history -- separate corrections to
Stage 1, each caught before shipping, none silently absorbed:** (1)
Algolia->Inkeep misattribution (site runs Inkeep, not Algolia; fixed
`8858beb`); (2) Inkeep client-widget key mistaken for a server-callable
search credential (documented in the two prior `loop-signal` STOP
entries -- Inkeep's server search API requires its own dashboard-issued
`INKEEP_API_KEY`/`INKEEP_ORGANIZATION_ID`/`INKEEP_INTEGRATION_ID`, not
authorized by the scraped client key); (3) `llms-full.txt` cited as a
keyless replacement but found, on independent re-fetch, not to contain
the needed config-reference content at all (the recorded Revise verdict
above). Each was caught by GATE A or independent verification, not by
an implementation failing downstream -- the final mechanism (direct
fetch of one already-cited, already-verified reference page) is also
the simplest of the candidates considered across this whole history:
one fetch, one known target, no relevance-scoring or credential-auth
problem to own.

**Discover-coverage note:** Not a late-added or reframed *option* --
ADR-03's three-option Considered Options set (docs-only, source-only,
three-stage) is unchanged since GATE B's original Accept. This cycle
revised only Option 3's internal Stage 1 *mechanism*, which is a
sub-detail of an already-chosen option, not a new candidate competing
against the original set.

**Rubric area supported:** Area 5 (risk/ethics) -- primary. A process
control (the second-order-claims check) was tightened mid-session and
was immediately exercised against real content, catching a genuine
error rather than remaining a theoretical improvement never exercised.
Also supports Area 4 (use of methods/best practices -- ponytail reuse of
the existing GATE B Edit branch instead of spinning up a redundant
Discover cycle for a record revision) and Area 1 (deliverable -- REQ-004
unblocked with a verified, simpler mechanism than any prior candidate,
subsequently carried through to `Done` at GATE C).

**Source refs:**
`decisions/adr-03-user-wants-config-docs-backed-by-source-fallback.md`
(`Gate A: Pass (2026-08-19)` marker below frontmatter; `## Decision
Drivers` "Replacement mechanism found, confirmed keyless -- then revised
again after GATE A caught a second-order-claim gap" bullet, containing
the sole "GATE A verdict: Revise." line; `## Consequences` "Stage 1
mechanism revised twice, post-Approval, GATE A re-run each time"
paragraph); `.claude/loop.md` `## 3. GATE A` "Second-order claims"
paragraph; `Requirements.md` REQ-004 row (current `Done` status, commits
`741b07c`/`22b1550`); the two prior `## loop-signal -- Implement STOP on
REQ-004 (ADR-03 Stage 1 blocker)` entries in this log (first and second
occurrence); commit `8858beb`; commit `2ed3050` ("ADR-03 Stage 1
revised... REQ-004/005/006 updated").

---

## 2026-08-19 -- deliverable -- REQ-006 (ToolAnnotations hints on `call_litellm`, ADR-04 Option 2) closes the ADR-04 auth-boundary pair

**Trigger:** GATE C cycle closed with a single-round Pass on REQ-006.
REQ-006 was filed by GATE C's own Coverage check while closing REQ-005
-- per that GATE C run's own report this session, not yet reflected in
any separate persisted findings section: ADR-04's Decision Outcome
recommended Option 2 (`ToolAnnotations` hints) as "a cheap complement"
to Option 1, but nothing tracked it. Per `loop.md`'s Coverage-check
rule, filed same tick.

**Implementation:** Added
`annotations=ToolAnnotations(destructive_hint=True, read_only_hint=False,
open_world_hint=True)` to `call_litellm`'s `@mcp.tool()` decorator, one
new test (`test_call_litellm_carries_write_annotations`), a docstring
addition -- committed as `litellm-mcp@loop-work` `d11a7d4`.

**Verdict trail:** GATE C round 1: Pass. Per GATE C's own report this
session (conversational memory only -- not yet persisted beyond
`Requirements.md`'s bare Notes cell): ponytail clean, `make test` 11/11,
`make lint` clean, `make check-pins` clean, check-scaffold clean,
idempotency N/A, README rule not triggered, field-correctness check
confirming real SDK fields, Coverage: complete, Duplication: none found,
Simplicity N/A.

**Closes the loop with REQ-005:** Both options ADR-04's Decision Outcome
recommended together (Option 1 primary, Option 2 complement) are now
implemented. Option 3 remains queued in `.claude/loop-inbox.md`.

**Rubric area supported:** Area 4 primary, also Area 1 and Area 5.

**Source refs:**
`decisions/adr-04-user-wants-write-calls-distinguished-from-reads-in-call-litellm.md`;
`Requirements.md`; `.claude/loop.md`; `.claude/loop-inbox.md`; commit
`d11a7d4`.

---

## 2026-08-20 -- deliverable -- REQ-009 (streamable-http entry point, ADR-07 Option 1) closes the ADR-07 cycle

**Trigger:** GATE C cycle closed with a Pass on REQ-009.

**ADR-07 verdict trail (per `decisions/adr-07-user-wants-server-reachable-without-a-local-stdio-subprocess.md`):** Proposed -> `Gate A: Pass (2026-08-20)` (recorded directly below frontmatter) -> GATE B: "Chosen: Option 1 (`streamable-http`). GATE B Accept, human-decided 2026-08-20." -> status flipped to `Approved` -> implemented -> GATE C Pass -> status now `Accepted` (frontmatter `status: Accepted`). REQ-009's own Notes cell in `Requirements.md` records the same GATE C outcome: "GATE C: Pass -- see `litellm-mcp@loop-work` 9e76c8c."

**Considered options (ADR-07 `## Considered Options`):**
1. `streamable-http` -- current MCP spec's standard network-exposure mechanism, matching every real-world precedent surveyed (this project's own `aws-api-mcp-server` architecture precedent, plus sibling `wklee610/litellm-mcp` and `TETRA-2023/litellm-mcp`), all defaulting to stdio and toggling via env var.
2. `sse` -- MCP spec's own deprecated legacy transport, kept only for backward compatibility; no surveyed precedent implements it.

Option 1 was chosen; no discover-coverage gap -- the two-option set was stable from Proposed through GATE B Accept, nothing added or reframed mid-cycle.

**Consequences (ADR-07 `## Consequences`, pre-hoc expected tradeoffs):**
- *If Option 1:* "Matches the current MCP spec and every real precedent surveyed. Cost: `app/server.py` needs a new `__main__` entry point (none exists today, the server is only ever run via the SDK's dev CLI wrapper), plus a host/port configuration decision and (eventually, separately) resolving `Deferred.md`'s ADR-06 trigger for client-facing auth, since a network-reachable server with no auth is a materially different risk profile than a local stdio subprocess."
- *If Option 2 (rejected):* "No real precedent adopts it... Cost: maintaining a deprecated transport with no evidence this project has any client that needs it."
- *Standing auth question note:* adopting either option reopens `Deferred.md`'s ADR-06 trigger (MCP-client-facing auth), previously unreachable because `TokenVerifier`/`OAuthAuthorizationServerProvider` are wired only for non-stdio transports.

**Implementation (`../litellm-mcp` commit `9e76c8c`):** Added `_run()` to `app/server.py` -- reads `MCP_TRANSPORT` (default `stdio`), and for `streamable-http` reads `MCP_HOST`/`MCP_PORT` (defaulting `127.0.0.1`/`8000`), dispatching to `mcp.run(...)`; guarded by `if __name__ == "__main__":`. The existing `mcp dev app/server.py` wrapper is unchanged and stays stdio-only per the ADR's stated cost -- the new entry point is invoked separately via `pipenv run python3 app/server.py`. Three new tests added (`tests/test_server.py`): default-to-stdio, streamable-http with explicit host/port, streamable-http with defaulted host/port -- each asserting the exact `mcp.run(...)` call via a mocked `app.server.mcp.run`. `README.md` gained a subsection documenting the `streamable-http` invocation path, citing ADR-07. Net diff: `README.md` +9, `app/server.py` +18, `tests/test_server.py` +43.

**Correction made:** None recorded -- ADR-07's option set and Decision Outcome were unchanged from Proposed through Accepted; no Revise or Reject round is present in the ADR file.

**Cost realized vs. predicted:** The predicted cost items ("new `__main__` entry point," "host/port configuration decision") match exactly what was implemented; the predicted follow-on ("resolving `Deferred.md`'s ADR-06 trigger... eventually, separately") is explicitly deferred, not resolved by this REQ -- both the ADR's Decision Outcome and REQ-009's Notes cell state it is "not part of this REQ," to be reopened as a fresh ADR.

**Rubric area supported:** Area 1 (deliverable -- REQ-009 closed Done with a working, tested transport option) primary; also Area 4 (use of methods/best practices -- decision matched precedent survey, cost/benefit stated pre-hoc in Consequences and realized as predicted with no scope creep into the deferred auth question) and Area 5 (risk/ethics -- ADR explicitly flags that a network-reachable, unauthenticated server is a materially different risk profile than local stdio, and defers rather than silently ships that gap).

**Source refs:** `decisions/adr-07-user-wants-server-reachable-without-a-local-stdio-subprocess.md` (frontmatter `status: Accepted`; `Gate A: Pass (2026-08-20)` line; `## Considered Options`; `## Decision Outcome`; `## Consequences`); `Requirements.md` REQ-009 row (status `Done`, Notes citing `litellm-mcp@loop-work` `9e76c8c`); `../litellm-mcp` commit `9e76c8c` ("REQ-009: add streamable-http entry point per ADR-07 Option 1").

---

## 2026-08-20 -- deliverable -- REQ-010 (`TokenVerifier` wired into `MCPServer`, ADR-06 Option 1) closes the ADR-06 cycle

**Trigger:** GATE C cycle closed with a Pass on REQ-010.

**ADR-06 verdict trail (per `decisions/adr-06-user-wants-mcp-clients-authenticated-before-tools-execute.md` and commit `471cad3`'s message):** First proposed 2026-08-19, GATE A Pass, then GATE B Deferred -- recorded in `Deferred.md` as unexercisable, since `TokenVerifier`/`OAuthAuthorizationServerProvider` are wired into `MCPServer` only for `streamable-http` transport and this project ran stdio-only. Restored this session once ADR-07/REQ-009 (Accepted/Done) added a real `streamable-http` entry point, firing the "Add when" trigger recorded in `Deferred.md`'s now-resolved ADR-06 section ("Trigger fired: ADR-07/REQ-009 added a `streamable-http` entry point"). On restoration: **GATE A round 1: Revise** -- two findings per the commit message ("fabricated quote, wrong line cite"): a fabricated verbatim quote attributed to LiteLLM's `virtual_keys` docs, and a wrong `run_stdio_async` line-number citation. Both fixed in the ADR text itself -- the current Decision Drivers section shows the corrected state: the LiteLLM docs bullet now paraphrases the `/key/info` response shape and explicitly disclaims verbatim quotation ("No single sentence on the page states this purpose in those words; the above paraphrases the endpoint's documented response shape, not a direct quote"), and the `run_stdio_async` citation now reads `mcp/server/mcpserver/server.py:1018-1025`. **GATE A round 2: Pass** on re-verify. **GATE B: Accept Option 1** ("`TokenVerifier`, RS-only... GATE B Accept, human-decided 2026-08-20"), status flipped to `Approved` -> implemented -> **GATE C: Pass** -> frontmatter now `status: Accepted`. REQ-010's own `Requirements.md` Notes cell records the same outcome: "GATE C: Pass -- see `litellm-mcp@loop-work` 6b7ae69."

**Considered options (ADR-06 `## Considered Options`, current state -- no durable pre-restoration source exists to confirm whether this section changed on restoration, unlike Decision Drivers where the ADR's own "Reopened, not new" paragraph explicitly states they were carried forward unchanged):**
1. `TokenVerifier` protocol (Resource-Server-only) -- verify bearer tokens on incoming requests without issuing them; plausible backing check against LiteLLM's own `/key/info`.
2. `OAuthAuthorizationServerProvider` (combined AS+RS) -- full OAuth authorization server: dynamic client registration plus `/authorize`, `/token`, `/revoke` routes via `create_auth_routes`, a 9-method provider interface.

**Consequences (ADR-06 `## Consequences`, pre-hoc expected tradeoffs per option):**
- *If Option 1:* "Closes standing question (b) with the lighter mechanism -- no new routes to host (`/authorize`/`/token`/`/register`/`/revoke`), no client-registration lifecycle to maintain. Cost: still needs a concrete `verify_token` implementation and a decision on what counts as a valid client credential -- reusing LiteLLM's own virtual keys via `/key/info` is plausible but unverified as a design... Ties client identity to LiteLLM's own key system, for better (no new identity store) or worse (MCP client identity is not independently managed from LiteLLM credentials)."
- *If Option 2 (rejected):* "Gives this MCP server full control over client registration and token issuance, independent of LiteLLM's own key system. Cost: significant new surface (four new HTTP routes, a client-registration store, token issuance/revocation logic) for a project whose stated scope is exposing LiteLLM's gateway capabilities, not operating an OAuth authorization server. The SDK's own docs frame this as the backwards-compatible/heavier path, not the recommended one."

**Decision Outcome scope note (explicit, not implicit):** "**Scope note, single-tenant only.** `verify_token` authenticates who is calling per request but does not propagate that identity into which LiteLLM credential the server then uses outbound -- today `app/server.py` uses one process-wide `LITELLM_PROXY_API_KEY` (ADR-05) for every call regardless of caller. For a single tenant this is a non-issue... across multiple tenants sharing one running process, Option 1 as decided here verifies callers but does not isolate them. This is the exact gap the pending multi-tenancy `loop-inbox.md` brief exists to research -- not resolved by this ADR."

**Implementation (`../litellm-mcp` commit `6b7ae692ffcdbd56d2202075fb7f300732a69b2d`, "REQ-010: wire TokenVerifier into MCPServer per ADR-06 Option 1"):** `LiteLLMKeyVerifier` class added to `app/server.py`, checking bearer tokens against LiteLLM's `/key/info`; wired only into the `streamable-http` path (no enforcement point exists for stdio, per the SDK's own `run_stdio_async` behavior cited in the ADR's Decision Drivers). Per the commit message: "Single-tenant scope: verified callers still share one process-wide `LITELLM_PROXY_API_KEY` outbound (documented limitation, ADR-06)." Diff: `README.md` +7, `app/server.py` +51/-2, `tests/test_server.py` +54.

**Discover-coverage note:** No gap found in the current state of the record -- the two-option set (`TokenVerifier` RS-only vs. combined AS+RS) is present and unchanged from GATE A Pass through GATE B Accept, this session.

**Rubric area supported:** Area 5 (risk/ethics) primary -- the GATE A Revise round is direct evidence of an AI-drafted citation error (a fabricated quote and a wrong line number) caught and corrected before the record advanced, and the Decision Outcome's explicit single-tenant scope note is a stated, not silently-shipped, risk boundary with a named follow-up (the `loop-inbox.md` multi-tenancy brief). Also supports Area 1 (deliverable -- REQ-010 closed Done with a working, tested auth mechanism) and Area 4 (use of methods/best practices -- Option 1 matched the SDK's own documented recommendation and the precedent survey of `aws-api-mcp-server`).

**Source refs:** `decisions/adr-06-user-wants-mcp-clients-authenticated-before-tools-execute.md` (frontmatter `status: Accepted`; `Gate A: Pass (2026-08-20)` line; "Reopened, not new" paragraph; `## Decision Drivers`; `## Considered Options`; `## Decision Outcome`; `## Consequences`); `Deferred.md` `## ADR-06 -- RESOLVED 2026-08-20` section; `Requirements.md` REQ-010 row (status `Done`, Notes citing `litellm-mcp@loop-work` `6b7ae69`); commit `471cad3` ("Unblock and accept ADR-06 (MCP client auth), file REQ-010..."); `../litellm-mcp` commit `6b7ae692ffcdbd56d2202075fb7f300732a69b2d`.

---

## 2026-08-20 -- deliverable -- REQ-011 (per-request LiteLLM token forwarding, ADR-08 Option 1) closes the ADR-08 cycle

**Trigger:** GATE C cycle closed (Pass) for REQ-011, implementing ADR-08 Option 1.

**Origin (GATE A):** ADR-08 was discovered this session from `.claude/loop-inbox.md`'s multi-tenancy RESEARCH brief (Discover subagent output) -- the brief itself is no longer readable verbatim, as `loop-inbox.md` is empty (already consumed post-dispatch), but REQ-010's own Notes cell in `Requirements.md` names it directly: "multi-tenant isolation is a separate, not-yet-decided gap (see `.claude/loop-inbox.md`'s multi-tenancy brief)." ADR-08's Context and Problem Statement confirms the trigger: ADR-06's Decision Outcome had explicitly named this gap and deferred it ("Option 1 as decided here verifies callers but does not isolate them"). GATE A: Pass, 2026-08-20 (per the ADR file's own `Gate A: Pass (2026-08-20)` line).

**Option set at drafting:** ADR-08 was drafted with two options already present -- Option 1 (per-request token forwarding) and Option 2 (server-side client-to-key mapping) -- so no option was added or dropped between GATE A and GATE B.

**Between GATE A and GATE B -- human-verified correction to Option 2's premise:** Human discussion checked LiteLLM's `/key/generate`/`/key/update` `metadata` field directly against docs.litellm.ai and web search. Confirmed: the metadata field exists and can hold a tenant identifier (write side). Confirmed absent: any endpoint to reverse-search/list keys BY a metadata value -- `/key/info` only resolves one already-known key. ADR-08's Considered Options section records this finding directly: "The documented key-management endpoints ... include no confirmed way to search/list keys BY a metadata value ... Without a verified reverse lookup, resolving 'this caller's identity' to 'the right outbound key' would still need a self-maintained index, not metadata alone." This sharpened the Decision Outcome: Option 2's assumed cheap "metadata-only" implementation path doesn't hold up, and its one real benefit has no current trigger in this project.

**GATE B:** Accept Option 1, human-decided 2026-08-20 (per ADR-08 Decision Outcome: "Chosen: Option 1 ... GATE B Accept, human-decided 2026-08-20"). REQ-011 filed.

**ADR-08 Consequences (pre-hoc expected tradeoffs, as recorded in the ADR):**
- *Option 1 (chosen):* "Closes the single-tenant gap ADR-06 named, with no new credential store or provisioning step. Cost: the MCP client's own LiteLLM key becomes the literal credential used for every downstream LiteLLM call it triggers -- any `allowed_routes`/budget/rate-limit scoping on that key (ADR-05's mechanism) now applies per-client rather than to the server as a whole ... Tightly couples this decision to ADR-06's specific mechanism ... would need rework if ADR-06 is ever revisited."
- *Option 2 (not chosen):* "Decouples MCP client identity from the specific outbound LiteLLM credential ... Cost: a new mapping store to provision, maintain, and rotate keys against -- significant new operational surface ... for a project with no other stated need for a credential-provisioning workflow yet."

**Implementation:** `../litellm-mcp`, branch `loop-work`. `_outbound_key()` added to `app/server.py`: uses `get_access_token()` when a verified caller exists (streamable-http), falls back to the static `LITELLM_PROXY_API_KEY` for stdio. Commits: `0aaa488` ("REQ-011: forward caller's own token as outbound LiteLLM credential"), `a76f489` ("REQ-011: add missing call_litellm forwarding test"), `a2930ac` ("REQ-011: fix stale LiteLLMKeyVerifier docstring").

**GATE C verdict trail:** A first GATE C dispatch on `0aaa488` did not reach a verdict -- per this session's own record (the subagent's task-notification reported "Agent terminated early due to an API error: API Error: Your computer went to sleep mid-response"), an infrastructure interruption, not a Reject/Revise. Before stopping it had already surfaced a real test-coverage gap (`call_litellm` had no forwarding test though `get_spend_logs` did), fixed in `a76f489` ahead of re-dispatch -- `a76f489`'s own commit message confirms this: "GATE C's interrupted run flagged that only get_spend_logs had test coverage for the forwarding path, not call_litellm." Re-dispatched fresh: round 1 verdict **Revise** -- `LiteLLMKeyVerifier`'s docstring still claimed the pre-fix shared-key behavior, directly contradicted by the diff this same REQ had just made; fixed in `a2930ac`. Round 2 verdict: **Pass**.

**Correction made:** Stale docstring on `LiteLLMKeyVerifier` corrected in `a2930ac` to no longer claim the shared-key behavior REQ-011's own diff had just removed.

**Rubric area supported:** Area 1 (deliverable -- REQ-011 closed Done, multi-tenant isolation achieved with no new infrastructure) primary; also Area 5 (risk/ethics -- the docstring Revise is a caught-before-merge AI documentation error, directly analogous to the citation errors caught earlier this session) and Area 4 (methods -- the metadata/reverse-lookup verification before GATE B avoided committing to an under-specified mechanism).

**Source refs:** `decisions/adr-08-user-wants-each-mcp-clients-litellm-calls-scoped-to-its-own-credential.md`; `Requirements.md` (REQ-010, REQ-011 rows); `Decisions.md` (adr-08 index row); `../litellm-mcp@loop-work` commits `0aaa488`, `a76f489`, `a2930ac`; this session's own record of the interrupted first GATE C dispatch's failure notification.
