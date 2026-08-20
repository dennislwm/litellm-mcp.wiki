# Written Application

## 1. Introduction

This project is a technical enablement built to showcase this application. It targets a client's infrastructure already running in production, but the project itself is not production ready -- it has been tested only against a local, non-production environment. The client did not request it -- it was self-initiated. We built it around an outer loop, not a single pass. The loop finds one candidate, drafts a decision record, and sends it through the automated architectural decision gate (Gate A). As the Architect, a human then accepts, edits, defers, or rejects the record. Only an accepted record moves to code. The second code review gate (Gate C) reviews the code against tests, lint, and the decision record's own claims. A human reviews the final evidence entry. We expected this structure to catch more errors than a single AI pass, at the cost of more review steps per change. We also expected a tradeoff inside each pass. Generative and agentic AI drafts decision records and code faster, but citation accuracy suffers.

This document works through that tradeoff. Section 2 shows our rubric self-score. Section 3 covers the benefits we saw. Section 4 and Section 5 split what the agent did correctly from what it did wrong, with causes. Section 6 covers our mitigations. Section 7 covers the risks that remain. Section 8 states which of our expectations we met, partly met, or missed.

## 2. Rubric Acceptance Criteria and How We Scored

We scored each area against the evidence we can cite, not against effort spent.

| Area | Acceptance Criterion | Self-Score (1-5) | Why |
|---|---|---|---|
| 1. Deliverables/work products supporting the solution | A working artifact, traceable to a decision record | 5 | Five requirements passed full review to Done. Each traces to an accepted decision record. Two of the five fixed a gap where the server checked each caller but still used one shared key for every outbound call. Forwarding each caller's own key closed the gap. |
| 2. Experience requirements specific to role | Evidence must show role-appropriate judgment (architecture, review, decision authority) | 4 | Gate A applied architectural-design judgment: it checked each decision record's option set and evidence before the Architect decided to accept, edit, defer, or reject it. Gate C applied code-review judgment: it checked each diff against tests, lint, and the decision record's own claims, before the Architect reviewed the resulting evidence entry. The evidence shows both the automated checks and the Architect's own decisions worked as intended. |
| 3. Inclusion of watsonx and/or Strategic Partner products | Anthropic products satisfy this area as Strategic Partner | 4 | Every decision, review, and implementation cycle ran through Claude Code and its subagents. The rubric counts this as satisfying the area. |
| 4. Use of IBM tools, techniques, methods, best practices | Evidence of a disciplined method, applied consistently | 4 | We used a repeated, from-scratch re-verification check. We used a dependency-reuse fix instead of a new package. We wrote a tightened rule against mistaking an artifact's existence for what it authorizes, and applied it right after. |
| 5. Discussion of risks/ethical concerns and how addressed | Risks named, with a shown catch or fix, not just a claim | 5 | We caught and fixed four citation-fabrication errors, two discovery-coverage gaps, and two cases where a found key was mistaken for proof of working access, each before it shipped. |

## 3. What Are Some Benefits Realized

Gate A caught citation risk before it shipped, four times, in one decision record. Gate A corrected each error before the decision advanced. None of the four reached an accepted, implemented state uncorrected. Section 5 names each instance and its cause.

We also gained a benefit by recording our own discovery step's blind spots instead of hiding them. Our automated option-generation step missed the real option space twice, and Section 5 names both gaps. Each time, a human question closed the gap, not the automated step. We named each gap in the record, instead of presenting the eventual option set as if it were complete from the start. This honesty is itself a benefit. It keeps the record clear about where judgment, not automation, closed the gap.

A third benefit came from catching an error before we wrote code. An agent found a real key in a scraped page. It treated the key's presence as proof that a backend was reachable, with no check of what that key was authorized to do. This happened twice, against the same decision record.

First, a scraped API key belonged to Algolia. The target site's own search backend was Inkeep, not Algolia. This was a vendor mismatch, not a working key at all.

Second, after that fix, a different scraped key was found. This key was Inkeep's, but it was a public, client-side widget key, meant only to run the page's own search box in a visitor's browser. Inkeep's own documentation states that its server-callable search API needs a separate, dashboard-issued key, and this project does not have it. A client-side key proves a search box exists on a page. It does not prove a server can call that page's search backend on this project's behalf.

Both times, we checked the vendor's actual documentation and found the gap before implementation. The chosen mechanism ended up simpler than every rejected candidate: one direct fetch of one already-checked page, with no relevance-scoring or key-authorization problem.

Smaller benefits followed the same pattern. We found a duplicate HTTP-client dependency and removed it. We used an equivalent dependency the project already had. We found a missing frontmatter field that made two subagents undispatchable, and fixed it. We wired the fix into the generator that produces future subagents, so this error class does not recur. We wrote a tightened verification rule mid-session and applied it right away to the next claim it covered. It caught a real error, not a theoretical one.

A further benefit came from closing the authorization question we expected to stay open. One decision wired token verification into the server, using the SDK's own protocol. This needed no new routes and no client-registration system. A follow-on decision closed the remaining multi-tenant gap. It forwards each caller's own credential downstream, with no new credential store. Both decisions accept a documented coupling to the chosen mechanism, in exchange for no new infrastructure.

## 4. What AI Agent Did Correctly

Gate A re-checked every decision driver from scratch, each round. It did not trust a prior round's citations. This check caught the paraphrase-as-verbatim error: a claim that had already passed one Gate A round got checked again, and Gate A found it wanting. The same check caught a one-word transcription error that an earlier correction had introduced. A less thorough check would have missed that error.

Gate C caught a real dependency-duplication error. A new direct package pin duplicated an equivalent dependency the project already had. Gate C did not treat the implementation as done once tests passed. When an implementation blocker sat outside what the agent could resolve without human input, the process stopped and reported the blocker. It did not guess at unavailable credentials or substitute an unreviewed mechanism. This happened twice for the same requirement, and the agent did not invent a workaround either time. A later implementation added advisory metadata to a tool call, to flag it as destructive to any calling client. It used the actual fields the SDK defines for this metadata, and did not assume a field's shape from its name.

Gate C found a real coverage gap before its own formal verdict. One tool sends the caller's own key onward instead of a shared one, but had no test for that path, though a related tool already had one. We closed the gap before the Gate C round that would confirm it. This matches the earlier dependency-duplication catch.

## 5. What AI Agent Did That Failed and Why

The most frequent failure was citation fabrication or overstatement in decision-record drafts. One record needed a fabricated quote removed. It needed a code example reattributed to its correct source. It needed invented wording replaced with the page's actual text. It needed a paraphrase, wrongly presented as a verbatim quote, rewritten. That is four distinct instances in one review cycle. Each had the same cause: a citation drafted from a summary or memory of a page, not a transcription of its actual text. Confidence in the claim outran what the cited source supported.

A second failure was the discovery step missing the real option space, twice. One decision started with two options, framed from an earlier decision's precedent. It never considered a broader mechanism. Another decision started with a two-stage design, and missed a fallback layer. Both cases had the same cause: candidate generation anchored to an existing pattern, instead of a broad search of the option space. The final option entered the record only because a human asked a question the automated step had not asked.

A third failure, related to the first, was mistaking an artifact's existence for what it authorizes, without a check against the artifact's documented contract. Gate A misidentified a search vendor from static HTML. Then a scraped client-side key was treated as evidence of a usable server-side backend. Then a text dump was cited as containing content that, on direct re-fetch, it did not contain. Each case had the same cause: confirming that an artifact exists is not the same as confirming what that artifact means. Each case skipped the second check at first.

Two smaller failures matched the same pattern. The generator produced two subagents without a required frontmatter field. This made them silently undispatchable, because the generator's own specification omitted the field. The implementation step pinned a direct dependency that duplicated one the project already had, because it did not check for an existing equivalent first.

The citation-fabrication pattern happened once more, on a later decision record. Review found a fabricated verbatim quote, attributed to a vendor's documentation, and a citation that pointed to the wrong line number in an SDK source file. The cause matched the earlier instances: a citation drafted from summary or memory, not the artifact's actual text.

A related documentation failure followed a later implementation, not a decision draft. A class's docstring still described a shared-credential behavior that the same change had just removed. The cause: the agent documented the previous behavior instead of the new state the change introduced.

## 6. What Are Some Mitigations We Took

For the citation-fabrication pattern, our existing mitigation caught all four instances: Gate A re-checks every citation from scratch, each round, with no trust carried from a prior round. We needed no new mitigation, only consistent use of this one. For the pattern above, where an artifact's existence was mistaken for what it authorizes, we added a new check to Gate A's instructions. It requires a check of any claim about what a cited artifact means, not only that it exists, against that artifact's documented contract, before approval. We applied this check right away to the next claim it covered. It caught a real content gap in a text dump that had been cited as sufficient.

For the discovery-undercoverage pattern, our mitigation each time was human-directed research, aimed at the option space the automated step missed. We disclosed the resulting gap in the record. We did not fold it in silently. For the missing-frontmatter defect, we fixed both affected files. We wired the fix into the generator that produces future subagents, so the same omission does not recur. For the duplicate-dependency defect, we dropped the direct pin. We switched to the equivalent dependency the project already had, and restructured the related documentation at the same time. For implementation-time blockers outside what the agent could resolve without human input, our mitigation was to stop and report the blocker, not improvise. We applied this consistently, both times it came up.

For the fabricated-quote-and-wrong-citation pattern on the later decision, the same from-scratch re-verification check, at Gate A, caught it. We corrected the record to paraphrase the vendor's actual response shape, and cite the correct source line, before the decision advanced. For the stale-docstring failure, we corrected the docstring to match the behavior the same change had introduced. A second Gate C round confirmed the fix.

## 7. What Are Some Risks Involved

The clearest standing risk: AI-drafted citations fabricate or overstate a source, if Gate A's from-scratch re-verification check lapses. Four instances in one review cycle show this is not a rare failure. A related risk: automated option-generation misses the real option space, and presents a narrower framing as complete, unless a human separately checks for what it missed. This happened twice. Both times, a human question the automated step had not asked closed the gap.

The citation-fabrication risk happened once more, on a later decision, a fifth caught instance in this project. A related risk sits in implementation-time documentation. A class's descriptive text can describe stale behavior after a change, if Gate C does not separately check the documentation text against the code it describes. We caught both risks here, but both show the same check is one lapse away from a miss.

A security-relevant risk: a scraped credential or artifact gets treated as evidence of a usable capability, without a check of its actual authorization model. This happened twice, against the same requirement, before Gate A caught it.

We had expected the question of which key the server uses outbound to stay open. Two further decisions closed it. Both decisions commit to a scoped, per-caller model: the server verifies each caller, then forwards that caller's own key downstream. This decision carries its own residual risk. Both decisions couple tightly to the specific mechanism chosen, and need rework if we revisit that mechanism. A caller's own credential also becomes the literal downstream credential for everything it triggers. Any scoping already applied to that credential now governs per caller, not for the server as a whole.

A tooling-scope risk also appeared. The allow-list that governs which external domains a review can fetch did not cover every domain a citation needed, more than once. This is a process gap, not a content gap, but it still risks the review check everything else here depends on.

A residual risk sits in the safety marker we added to flag destructive tool calls. This marker is advisory metadata for a calling client, not an enforced restriction. Its protective value depends only on whether the client honors the marker.

## 8. Conclusion

We expected the outer loop to catch more errors than a single AI pass, at the cost of extra review steps. We also expected a tradeoff inside each pass, where faster drafting cost us citation accuracy. Both expectations held. Gate A and Gate C caught every fabrication, every mistaken-key case, and every content gap named above, before an implementation depended on it.

Beyond these two expectations, two further findings stand out. Automated discovery only partly found the real option space on its own. On two decisions, a human question, not the automated step, closed the option-space gap. The coverage we got was real, but not autonomous.

We also resolved a question we did not expect to close: which key the server uses for its own outbound calls. Two decisions closed it, with a scoped, per-caller model that verifies each caller and forwards that caller's own key downstream. This resolution carries the coupling and scope risk named in Section 7. It is not a clean close.

Against the rubric, no single area stands out as the clearest gap. Areas 2, 3, and 4 each score 4, one point under the 5 we hold in Areas 1 and 5. Area 2's evidence now includes the Architect's own decisions at Gate A and Gate C, not only the automated checks that fed them. The risk-and-ethics area, at 5, is where our expectations and our score match most closely. This is the area we built our evidence trail to support.
