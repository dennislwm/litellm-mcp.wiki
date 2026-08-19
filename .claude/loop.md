# Autonomous loop -- litellm-mcp

## Bash discipline (read this before every tool call)

ONE command per Bash call. No `cd`, `&&`, `||`, `;`, pipe, `$(...)`, or
`2>/dev/null` -- any of these makes the call prompt however ordinary the
programs inside it are, and `2>/dev/null` additionally hides the error
that explains the failure. Crossing into the sibling repo changes
nothing: use `git -C ../litellm-mcp <verb>` and paths relative to this
wiki's own working directory, never `cd`. NEVER edit with `sed -i` -- use
the Edit tool; a blind in-place regex rewrites every match with no diff.
Name the dependency-source path literally rather than deriving it with
command substitution. The single test invocation is `make test` (run
from `../litellm-mcp`, via `git -C`-style relative-path Bash, never
`cd`); lint is `make lint`;
pin check is `make check-pins`.

## Context / Scope

This project builds an MCP server exposing **LiteLLM's own gateway
capabilities** (cost tracking, guardrails, load balancing/routing across
100+ providers) as MCP tools callable by an MCP client -- the **inverse**
of LiteLLM's built-in MCP Gateway feature, which routes an MCP client
*through* LiteLLM to *other* downstream MCP servers. This project is a
separate, complementary surface. **Do not duplicate or extend LiteLLM's
own MCP Gateway feature.** A candidate whose shape is "let an MCP client
reach other MCP servers via LiteLLM" is out of scope regardless of how
well-evidenced it is -- the scope is "expose LiteLLM's own gateway
capabilities as MCP tools," full stop.

**Standing open question -- surface evidence, do not resolve.** This
project's auth model is undecided: (a) how the MCP server authenticates
to LiteLLM's own API (a shared master key vs. a per-tenant virtual key),
and (b) whether/how the MCP server authenticates or authorizes its own
MCP clients, if at all. Discover should flag any finding bearing on
either question (LiteLLM docs on virtual keys/RBAC, MCP SDK auth
primitives, awslabs/mcp server auth conventions) as evidence toward a
future decision record -- it is not this loop's job to decide it on any
single tick, only to keep surfacing evidence until a human settles it
through the normal GATE A/GATE B flow.

Sibling code repo: `../litellm-mcp`, relative to this wiki's own
directory (public GitHub repo: `dennislwm/litellm-mcp`).
This wiki: `.` (public: `dennislwm/litellm-mcp.wiki`).

**This project's purpose extends beyond the MCP server itself.** The
server is the vehicle, but the written application (`Rubric.md`,
`EvidenceLog.md`, `WrittenApplication.md`) documents how generative/
agentic AI -- this loop's agents, skills, and gates -- was used to
deliver it. GATE A/GATE C's engineering verdicts, including caught AI
errors (fabricated citations, misattributions) and loop STOPs, are
primary evidence for the written application's risk/ethics criterion,
not just engineering byproduct.

## Setup

Idempotent working-branch bootstrap, run at the start of every tick.

**Git precondition, checked first, every tick.** Run
`git -C ../litellm-mcp rev-parse HEAD`.
If this fails (repo not yet git-initialized), PRINT "litellm-mcp is
not yet a git repository -- human action required (git init, initial
commit, remote, branch protection on the default branch) before this
loop can run" and STOP the tick. Do not run `git init` yourself -- this
is an identity/infra decision for a human, the same reason `create
scaffold` never runs `git init` either. Same check for the wiki
(`git -C . rev-parse HEAD`); if it fails, STOP with the same message
naming the wiki repo.

Once both repos pass the precondition: branch the CODE repo only (create
`loop-work` off its default branch if it doesn't already exist locally --
`git -C ../litellm-mcp checkout -b loop-work` the first time, `git -C
../litellm-mcp checkout loop-work` thereafter). Do NOT branch the wiki --
every write there is a reviewed artifact, and a wiki work branch forces a
commit-to-default-then-merge-forward dance for every config fix.

**Drift check, every Setup.**
`git -C ../litellm-mcp merge-base
--is-ancestor <default-branch> loop-work`. Non-zero exit means the
default branch moved since `loop-work` branched (a commit landed
directly on it, outside `land loop`'s merge flow). PRINT one line naming
the drift and STOP the tick before dispatch. Do not auto-merge.

**Fallback-cron self-heal, checked every Setup, not just once.**
`CronCreate` jobs are session-only. Call `CronList` here, every time
Setup runs. If the recurring wake job described in Cadence below is not
present, create it now -- do not wait for a tick to notice it's missing,
and do not skip this because a tick ran recently.

**Any STOP in this Setup section (git precondition failure, drift check,
a missing cron job needing self-heal) dispatches Writer + GATE D + GATE E
(see below) with the stop reason, same as a closed GATE A/C cycle.** The
outer loop's own interruptions are evidence, not just infrastructure
trivia -- see Context/Scope above.

## Each iteration -- 0. BEFORE dispatch

Print any decision record still in the `Proposed` state: title, considered
options, the trade-off. Printing is not a unit of work and never
consumes the tick.

## 0. Dispatch (exactly one, in order)

a. Any `Approved` decision record in `decisions/` whose filed REQ is not
   marked `blocked:` -> implement it, lowest number first; else any
   `Rejected` decision record carrying `loop: take` in its Notes (and
   not also marked `blocked:`) -> re-run GATE A on it, lowest number
   first. Fresh "revise once" budget, independent of prior GATE A
   history. If this fresh run also lands on Reject, append
   `blocked: <reason>` immediately so dispatch never re-selects it.
   Implement (step 5) marking a REQ `blocked:` on STOP is the same
   `blocked:` this rung must skip -- see step 5's STOP branch.
b. Else any Open LOOP-SURFACED requirement in `Requirements.md` (an
   ADR-derived REQ, or a confirmed defect recorded as a REQ) -> fix it,
   LAZIEST first (fewest lines and files, not oldest), skipping anything
   marked `blocked:`. Loop-surfaced means its Notes cell carries either a
   recorded GATE A Pass verdict (ADR-derived REQ) or a cited, verified
   defect trace (confirmed-defect REQ, per step 1's Defects rule -- these
   skip GATE A entirely) -- a bare `Open` status set directly by a human
   via `add req` is NOT loop-surfaced and is never eligible here unless
   that human also adds `loop: take` to the Notes. `loop: take` always
   means "already fixed and ready to re-grade," never "figure out what's
   wrong" -- never added by the loop itself.
c. Else -> discover new work, UNLESS a decision record is already parked
   `Proposed` awaiting GATE B. Self-stop naming the record if so.

## 1. Discover

Check `.claude/loop-inbox.md` FIRST. Missing or empty -> fall through to
the normal source below. Non-empty, no `RESEARCH:` prefix on line 1 ->
that content IS this tick's decision candidate verbatim, skip discover's
own research, proceed to whichever gate it still needs. Non-empty, with
a `RESEARCH:` prefix -> dispatch the `discover` subagent (below)
substituting this brief for its own priority-ranking step; its full
rubric still applies. Either way, truncate the inbox file to empty
immediately after reading (never delete the file).

Otherwise, dispatch the `discover` subagent (`.claude/agents/discover.md`)
every tick. Its source priority, exactly:

1. LiteLLM's own docs/OpenAPI/SDK reference (https://docs.litellm.ai/docs/)
   for the API contract this project wraps.
2. The official Python MCP SDK's own source/docs
   (https://github.com/modelcontextprotocol/python-sdk) for how
   tools/resources are defined in code.
3. The awslabs/mcp GitHub repo (https://github.com/awslabs/mcp,
   especially `DEVELOPER_GUIDE.md`) for server directory-layout and test
   conventions.
4. This wiki's own `Requirements.md` / `Decisions.md` / `Conventions.md`
   / `Tests.md` -- last-resort fallback only when 1-3 answer nothing.
   When this source is reached, also run this wiki's own `triage`
   checklist directly (Open/In Progress REQs, Deferred triggers,
   Proposed ADRs, REQs with no TST coverage). If triage finds a Deferred
   REQ whose "Add when" trigger has already fired, flip it to Open in
   `Requirements.md` directly, same tick, no gate -- a fact correction,
   not new work.

Discover's PRIMARY output is a decision candidate carrying into step 2.
Defects found along the way are SECONDARY -- gated and recorded (see
below), never consuming the tick themselves.

**Defects.** This wiki already defines a read-only diagnostic that
reports proposed fixes without applying them: `check scaffold` (layout,
root Python files, untracked artifacts, Makefile targets, dependency
pins, README structure -- all defined in this wiki's `CLAUDE.md`). Any
defect shaped like something `check scaffold` already covers -> that IS
the defect gate, reuse it, write no separate gate. Any other defect (a
code-logic bug once `app/` has content, a doc/code mismatch) -> put it
through a DEFECT GATE of three objective checks: the cited file:line
trace verifies against the code; nothing sanctions the behaviour or
forbids the obvious fix; not already covered by an existing REQ/ADR.
CONFIRMED -> record as an Open REQ with Notes citing the verified
file:line trace -- defects skip GATE A/B entirely, since a bug is a bug
and needs only verifying, not deciding. DISCARD/unverified -> record as
Rejected in the relevant table WITH the reason, never delete. REFRAME ->
correct the framing, then record.

Before proposing a candidate, check `decisions/` for any Rejected ADR
touching the same pain point.

The tick ends at steps 2-4 or step 7 below -- never on a recorded defect
alone.

## 2. Propose

A decision record in `decisions/adr-NN-short-title.md`, status
`Proposed`, minimum two genuine mechanisms (status quo never counts, per
this wiki's own ADR-format rule), evidence URLs the human can check.
Carry the discover agent's EVIDENCE block verbatim into Decision Drivers.
Title framed from the user's perspective ("User wants X"), per this
wiki's `CLAUDE.md`. No UI-bearing options in this project (MCP
server/CLI surface, no widget/screen/layout) -- skip the mockup step
entirely.

## 3. GATE A (automated, ponytail)

Dispatch `.claude/agents/verifier.md` in GATE-A mode. It also checks the
candidate against this wiki's referenced ADR methodology
(https://github.com/dennislwm/playradar/wiki/ADR -- Anti-Practices,
Definition of Done) for qualitative content, not just format (this
wiki's own `CLAUDE.md` already duplicates the format rules). "Sprint or
rush" also covers a class-level title claim (e.g. "ADR for auth model")
paired with a mechanism hardcoded to one instance -- check the trigger
condition is parameterized, not a hardcoded literal, whenever the title
claims class-level scope.

**Second-order claims.** A first-order claim states what a cited
artifact IS (a key exists, a file contains X). A second-order claim
states what that artifact MEANS -- that it "unblocks"/"resolves"/
"enables" whatever it's cited for. Any section of the record (Decision
Drivers, Considered Options, Consequences, Decision Outcome) making a
second-order claim must verify it against the artifact's own documented
contract before Pass -- a first-order claim being accurate does not make
the second-order claim built on it true. This check re-fires on any
post-Approval correction to the record too: a correction is new
evidence, not a rewording exempt from GATE A.

No `Implementation.md` Invariants section exists yet in this wiki -- skip
the Invariants line until the first ADR that needs to assume a prior
one's guarantee still holds creates that section (per this wiki's own
artifact-placement rule 1: don't pre-build speculatively).

**Rubric-coverage check.** One stated line: `Rubric coverage: complete` /
`Rubric coverage: gap -- <this section's requirement not yet checked by
verifier.md's GATE-A mode>`. Compares this section's requirements
(ponytail + the referenced ADR methodology) against what
`agents/verifier.md`'s GATE-A mode actually checks, flagging drift if
this section grew a requirement the checklist doesn't enforce yet.
Non-blocking to the ADR's own verdict.

PRINT the record's title and verdict always. Reject -> status
`Rejected`, append findings verbatim under `## Gate A Findings`, keep it
registered, STOP. Revise -> revise once. Pass -> append a `Gate A:
Pass (<date>)` line, then proceed to GATE B.

On explicit Reject, or the revise cap exhausted without either (the
record stays `Proposed`, unresolved): dispatch Writer + GATE D + GATE E
(see below) with the full verdict trail now -- there is no GATE B to
follow in either case.

On Pass: proceed to GATE B first. Dispatch Writer + GATE D + GATE E only
once GATE B actually closes with a human answer (Accept, Edit's re-run
verdict, Defer, Reject, or Hold), carrying that decision into the
verdict trail alongside GATE A's. "No answer" is not a closure -- it
means GATE B is still pending, so wait, do not dispatch. Do not dispatch
Writer + GATE D + GATE E in parallel with GATE B -- the evidence entry
should describe the full cycle including how a human resolved it, not
just the automated half.

## 4. GATE B (human)

PRINT the record's title, considered options, and trade-off, one
sentence per field. Offer: "Want the full option comparison (persistence
/ user friendliness / reliability / idempotency / risks / dependencies /
future-proofing / maintainability / costs / benefits / performance /
UI-reactivity / public issues research / library maturity / active
maintenance / official-package status) before deciding?" -- yes -> invoke
`i-have-adhd` if installed, else answer plainly, then park and continue.

- Accept -> status `Approved`. File ONE REQ now in `Requirements.md` if
  none exists yet for this ADR (status Open, description mirroring the
  accepted option, Notes citing this ADR by number), same tick, no
  separate gate. Implement (step 5) always operates on this REQ, never
  the ADR text directly.
- Edit -> apply changes, re-run GATE A; Pass -> `Approved`.
- Defer -> add a `Deferred.md` entry with an "Add when" trigger (create
  `Deferred.md` now if it doesn't exist -- this is its first-use
  trigger), erase the ADR.
- Reject -> status `Rejected`, ADR kept.
- Hold -> stays `Proposed`, add `Held: <reason>` line. Does NOT block
  dispatch rung (c).
- No answer -> stays `Proposed`, no `Held:` line. DOES block rung (c)
  until answered.

Commit `Approved`, `Rejected`, and `Held` records.

## 5. Implement

On `loop-work`. Implement the REQ GATE B's Accept branch filed.

If the Approved mechanism turns out not to work once implementation
starts: no human present/steering -> leave the ADR `Approved`, STOP,
surface the blocker, let a human decide later -- mark the REQ
`blocked: cannot fix -- <reason>` in its Notes, same marker and same
reason step 7 uses, so dispatch rung (a) skips it on future ticks
instead of re-discovering the identical blocker. A human IS actively
directing the pivot -> edit the ADR with the new mechanism, then run a
FRESH, EXPLICIT GATE B round on the pivoted mechanism before treating it
as settled.

## 6. GATE C (automated)

Dispatch `.claude/agents/verifier.md` in GATE-C mode: ponytail + `make
test` + `make lint` + `make check-pins` + this wiki's own `check
scaffold` audit table (layout, root Python files, untracked artifacts,
Makefile targets, dependency pins, README structure -- all already
defined in this wiki's `CLAUDE.md`) + idempotency (any diff writing
persistent state needs a test proving a second run doesn't corrupt or
duplicate). Also: any new operator-facing manual/usage step needs
`README.md` documentation, or it's a blocking finding.

Reject -> leave ADR `Approved`, STOP, surface findings. Revise -> fix
once. Pass -> flip ADR to `Accepted`, update `Decisions.md` (create
`Decisions.md` now if it doesn't exist -- first-use trigger).

On Reject or Revise: append findings verbatim under a `## Gate C
Findings` heading in the REQ's Notes (mirroring GATE A's ADR append) --
`writer` needs a durable source to cite once this tick's context is gone.

Either way this cycle closes (Pass or Reject): dispatch Writer + GATE D
+ GATE E (see below) with the full verdict trail.

No `Implementation.md` Invariants section yet -- skip that check (same
reasoning as GATE A).

**Coverage check.** One stated line: `Coverage: complete` /
`Coverage: gap found -- <description>`. Reads the ADR's Considered
Options and Consequences, checks whether the diff leaves a named site
uncovered. Non-blocking; on `gap found`, the TICK files a new REQ
immediately (Open, Notes citing both ADR and this REQ), same tick, no
extra gate. PRINT the new REQ's number and description.

**Rubric-coverage check.** One stated line: `Rubric coverage: complete` /
`Rubric coverage: gap -- <this section's requirement not yet checked by
verifier.md's GATE-C mode>`. Compares this section's requirements
(ponytail, `make test`/`lint`/`check-pins`, `check scaffold`'s table,
idempotency, README-doc rule) against what `agents/verifier.md`'s GATE-C
mode actually checks, flagging drift if this section grew a requirement
the checklist doesn't enforce yet. Non-blocking to the diff's own
verdict.

**Duplication check.** One stated line: `Duplication: none found` /
`Duplication: repeats <location> -- <reason a shared version wasn't
used>`. Non-blocking. Grep the whole codebase, not just the diff's own
files.

**Simplicity check.** One stated line: `Simplicity: N/A` / `Simplicity:
<0-3> -- <evidence>`. Scores only whether this diff added a material
design boundary (new public interface, new persistent-state shape, new
cross-module dependency) without a credible alternative recorded anywhere
in the ADR or diff -- the one gap left after ponytail (SRP/reuse/dead
flexibility) and the Duplication check above (single knowledge
ownership) already grade this diff. Non-blocking. Most diffs are `N/A`.

## 7. Fix a defect (reached only from dispatch b)

DECISION TEST first: if a second plausible approach can be named, STOP
-- it is a decision, not a defect, return to step 2 flow instead. A
failing test is required before repair for a CODE change; a doc-only fix
(a comment, a README correction) ships without one -- the diff is the
check and GATE C still grades it. Make the smallest change that turns
red green, run GATE C.

Every non-closing exit marks `blocked: <reason>` in the REQ's Notes
(`blocked: is a decision, not a defect -- <approaches named>` or
`blocked: cannot fix -- <reason>`) so dispatch never re-selects it.

## Writer + GATE D + GATE E (auto, on any closed GATE A/GATE C cycle or loop STOP)

Dispatch `writer` (`.claude/agents/writer.md`) with the closed cycle's
record (ADR or REQ) or the STOP reason, and its full verdict trail.
Writer returns one drafted entry -- it does not write any file.

Dispatch `.claude/agents/verifier.md` in GATE D mode on that entry.
Reject -> drop the entry, no revise. Revise -> one shot; a second Revise
escalates straight to GATE E instead of looping. Pass -> proceed to
GATE E.

**Outer loop, defined.** GATE D's citable record is this session's
own history -- every tool call, subagent dispatch, and reported
result in the current conversation, from Setup through the present
tick -- not a prior session's transcript, not an assumption carried
from general knowledge. This record is signal, not noise excluded for
lack of a file: GATE D may cite a verdict already reported this
session directly, without a durable file backing it, as long as the
entry says so plainly (e.g. "per GATE C's own report this session").

**Outer-loop-scope check.** One stated line, same shape as GATE A/C's
other coverage checks: `Outer-loop scope: complete` / `Outer-loop
scope: narrow -- <a legitimate source this scope excluded>`.
Non-blocking to the entry's own verdict; a persistent `narrow` finding
across entries means the definition above needs widening, not that
GATE D should keep excluding it.

GATE E (human): print the entry in full. Accept -> append it to
`EvidenceLog.md` (create the file now if it doesn't exist -- first-use
trigger). Revise -> back to writer once with the human's stated feedback.
Reject -> drop it, do not append.

None of this blocks the tick's own dispatch rung -- Writer/GATE D/GATE E
run alongside, not instead of, the tick's normal Implement/GATE C flow.

## Editor + GATE F (auto after GATE C Pass; also manually invocable)

Dispatch `.claude/agents/editor.md` after a GATE C Pass, with
`EvidenceLog.md` and `Rubric.md` as input. Also invocable manually at any
time (e.g. to fold in a `delivery-approach` entry from a GATE A cycle
that hasn't reached GATE C yet, or before an actual submission). Editor
follows its own ladder (incremental patch vs. full rewrite, ponytail pass
on its own draft, rubric self-check, first-person voice, paragraph cap,
enforced word-count target) and returns the assembled text -- it never
writes `WrittenApplication.md` itself.

Before presenting to GATE F, the tick lints editor's draft with the
installed `simple-english` plugin (`ste_lint.py --type descriptive` on
the assembled text). Violations found -> one bounded pass back to
editor, mechanics-only, same cap as GATE D. Clean, or after that one
pass -> present to GATE F as normal.

GATE F (human, no automated pre-check -- every underlying claim already
passed GATE D/E, so a second automated grounding pass is redundant):
print editor's output, which rung it took, and its rubric self-check.
Accept -> write `WrittenApplication.md`. Revise -> back to editor once
with the human's stated feedback. Reject -> discard this run's output;
existing `WrittenApplication.md`, if any, stays untouched.

## State

`.claude/loop-state.json`, GITIGNORED, progress events only. Anything
that must survive belongs in a REQ, an ADR, or a commit message.

## Cadence

Wake delay: **20 minutes (1200s)**. `/loop wake` (or plain `wake`)
resumes immediately, ahead of schedule.

Sole wake mechanism: one recurring `CronCreate` job (`recurring: true`,
cadence 1200s), armed once at generation time or the first tick if
missing (see Setup's fallback-cron self-heal above) -- never re-armed or
cancelled by tick logic. At the START of every tick, before dispatch,
write the loop-state file's `last_tick` timestamp. The cron job's prompt
(plain text): read `last_tick`; more recent than 1200s ago -> no-op and
stop; otherwise -> run the tick now.

If invoked through the generic `/loop` skill's dynamic-pacing wrapper
instead of a cron firing: still run Setup's cron self-heal first. Once
confirmed armed, do NOT also call `ScheduleWakeup` at tick end -- that
reintroduces a dual wake mechanism. Let the wrapper's dynamic loop end
silently; the cron job wakes the next tick.

`CronCreate` recurring jobs auto-expire after 7 days -- re-arm once if
that's ever hit.

## Boundaries

Work only on `loop-work` in the code repo; NEVER push to any remote.
Merging and pushing are human actions (`land loop`). Escalate production
writes, secret reads, and external network calls beyond the named
discover-source domains.
