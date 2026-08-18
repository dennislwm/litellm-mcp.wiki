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
