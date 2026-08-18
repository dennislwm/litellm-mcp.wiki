# Written Application

## Table of Contents

1. [Introduction](#1-introduction)
2. [Our Methodology and Goals](#2-our-methodology-and-goals)
3. [What Are Some User Pain Points Addressed](#3-what-are-some-user-pain-points-addressed)
4. [What AI Agent Did Correctly and What AI Agent Did That Failed and Why](#4-what-ai-agent-did-correctly-and-what-ai-agent-did-that-failed-and-why)
5. [What Are Some Mitigations We Took](#5-what-are-some-mitigations-we-took)
6. [What Are Some Risks Involved](#6-what-are-some-risks-involved)
7. [Conclusion](#7-conclusion)

## 1. Introduction

We document two related pieces of work from a single project: an architecture decision governing how our tools reach an external gateway service, and the operational infrastructure we used to review both that decision and its implementation. Before any specific work is described, the architecture decision's own analysis of consequences set out what we expected.

We compared two structurally different integration approaches. Each carries a distinct benefit-and-cost profile. One approach avoids requiring a separately deployed external service, at the cost of partial feature coverage until we extend certain capabilities to match. The other grants full access to the external service's feature surface, at the cost of requiring that service to already be deployed and reachable.

Both approaches carried an unresolved risk: neither settles how we manage authentication and credentials. Choosing between them was expected to change how urgently that risk needed attention, not remove it. We also expected a reward tied to the cost difference between the approaches in new dependencies required, expected to be smaller than it first appeared. Verifying this required committing to one approach first, then verifying the result.

What follows covers our methodology and the pain points we addressed. It also covers what worked and failed, the mitigations we took, and the risks that surfaced against these expectations.

## 2. Our Methodology and Goals

Our decision record states its goal: settling how our tools reach the state of the external gateway service they depend on. This choice was between two different integration mechanisms, and it determines every downstream dependency and tool implementation. We pursued this goal through a gated review, run through Claude Code's subagent-dispatch mechanism, a named-agent registry.

We drafted the decision record, then passed it through a dedicated verification gate. That gate's only job was source-grounding: verifying every cited claim was present, in the form claimed, on the page it cited. We deliberately designed the gate to re-verify every claim from scratch on each round, rather than carry forward trust from a prior round's corrections. This design choice let later rounds catch problems that earlier rounds missed.

Once we accepted the decision record, a second, separate gate reviewed the resulting implementation itself, not only its citations. That review re-verified the actual code and dependency changes from scratch on each round, not only the items a prior round flagged.

A second, distinct goal was keeping our automated review mechanism able to run at all. When part of that mechanism failed outright, we applied root-cause comparison, not the first plausible explanation. We compared the failing components field-by-field against components that already worked correctly in the same environment, until we found the actual point of difference. We found no evidence supporting a broader statement of project goals beyond these.

## 3. What Are Some User Pain Points Addressed

Our reviewed record does not describe pain points from an end user's perspective: no user complaint, survey, or external report is documented. What we do have are problems internal to our own delivery process.

The first was a hard blocker: two components our automated review process depends on failed to invoke at all. Each returned a generic "not found" error with no indication of the missing field. Every review step that needed either component was blocked until we resolved this.

The second was a standing risk to decision quality. A decision record moving through review carried claims attributed to source pages that, on inspection, did not say what was claimed. Left unaddressed, this is a pain point for anyone who later relies on the record as an accurate account of its cited sources.

The third surfaced only once we implemented the decision. Our first build of the chosen approach added a direct dependency that duplicated an equivalent client our existing dependency already provides. The same build left a documentation gap in how our setup steps were ordered and separated from day-to-day use.

Left unaddressed, the duplicate dependency is an unnecessary addition to our dependency surface. The documentation gap is also a pain point for anyone onboarding onto the project. Beyond these three, our evidence log does not document a broader set of user-facing pain points.

## 4. What AI Agent Did Correctly and What AI Agent Did That Failed and Why

For the infrastructure failure, we compared the failing files' configuration against already-working files in the same environment. This isolated the actual missing field within one diagnostic pass.

For the decision record, our verification gate re-verified every claim from scratch on every round, rather than trust earlier corrections. This habit let it catch problems in later rounds that survived earlier rounds undetected. One case involved a claim whose underlying conclusion was directionally correct, but whose specific cited source was still wrong. The same discipline let the decision record eventually clear verification, and the same pattern repeated at the implementation-review gate.

What failed, and why: our first attempted fix for the infrastructure failure placed suffixed copies of the components into a different registry location. That fix was based on a hypothesis -- a symlink or registry-scope mismatch -- that turned out wrong. It consumed a step and did not fix dispatch. Diagnosing the actual cause required abandoning that hypothesis and comparing configurations directly.

For the decision record, four full rounds of correction were not enough to reach a final verdict on their own. What Are Some Risks Involved, below, details the specific pattern of caught errors across those rounds. The real cause was structural, not incidental: fixing one round's problem did not guarantee the next round stayed clean. A single round's correct fix does not by itself establish that the whole artifact is clean.

## 5. What Are Some Mitigations We Took

For the infrastructure failure, our immediate mitigation added the missing configuration field to both affected components and committed the fix. The same field was also missing from the specification we use to generate this class of component. We addressed that source directly: we edited the generation instructions to list the missing field first, and edited the generator's audit checklist to verify that field explicitly.

We independently verified both corrections afterward by direct comparison against the committed changes, not accepted on the strength of a fix described as done.

For the decision record, our mitigation across four inconclusive rounds was procedural. We extended the record's findings section to document each round of correction. We deliberately left its status unresolved, rather than advance it on the strength of several revisions alone. We only advanced it once an additional, human-directed round re-verified every claim from scratch and found none outstanding.

Once we implemented the decision, a comparable mitigation applied to the build itself. Rather than accept a first implementation as complete, our review gate identified a dependency-duplication defect and a documentation-structure gap. It required both corrected, and only then did we re-verify the full set of items and accept the result.

## 6. What Are Some Risks Involved

The dominant risk this work surfaced was source fabrication in AI-assisted drafting. Claims were attributed to a source page that, on inspection, did not support them. This took three forms: invented wording never present on the page, and misattribution to the wrong section of a real page. A paraphrase presented as an exact quote was the third.

This was not a single incident. Across five independent verification rounds, we caught six distinct instances, some surviving one round's correction only to be caught fresh in a later round.

When a final round re-verified every claim from scratch and found none outstanding, we closed this risk out.

A second risk surfaced once we implemented the decision rather than only drafted it. An unnecessary duplicate dependency was added to our dependency surface in the first build. We later caught and removed it in favor of an already-installed equivalent. If left uncaught, it ships a redundant dependency with its own version and maintenance surface for no functional gain.

A third risk remains open rather than resolved. Our chosen integration approach requires the external gateway service to already be deployed and reachable. How we authenticate against it is a separate, unsettled question: a master credential versus a narrower, scoped one. Neither the decision record nor the implementation work settles it.

This risk is no longer hypothetical now that a tool that calls the external service exists. It is a concrete, unresolved condition attached to a shipped capability, not an abstract concern.

A fourth, smaller risk is procedural. Our infrastructure investigation left behind an artifact of its own abandoned hypothesis: untracked copies of the affected components sitting in a separate registry location. These copies no longer serve a purpose and remain in place, per the evidence we reviewed. This is a lower-severity gap in our own hygiene, disclosed here rather than omitted.

## 7. Conclusion

In actual outcome, the benefit we realized matched our architecture decision's original benefit-and-cost comparison more closely than our early review rounds suggested. We resolved the decision: we chose the approach granting full access to the external service's documented feature surface. We delivered a working tool built on it, and directly verified the expected reward, rather than leaving it theoretical.

The actual dependency delta was smaller than the alternative first suggested. In fact, no new dependency was needed once we caught and removed a duplicate in favor of one we already had.

We realized the expected cost as anticipated: our tool depends on the external service already being deployed and reachable, exactly as our pre-work comparison described.

Our actual risk-and-reward balance diverged more from what we expected going in. We expected an architectural risk: an unresolved authentication question that either integration option leaves open. That risk did materialize as expected, now attached to a shipped tool rather than a hypothetical choice.

But it was not the risk that consumed the most review effort. As detailed in What Are Some Risks Involved above, a repeated pattern of source fabrication and a dependency-duplication defect dominated the work instead. Neither was anticipated in our decision record's own analysis of consequences.

The gap between what we expected and what actually happened is therefore this. Our introduction framed risk and reward entirely around the architectural choice between two integration mechanisms and its unresolved authentication question. That framing was correct but incomplete. The expected reward and risk both materialized as described.

What we did not anticipate was a set of process-level risks, and that is what actually dominated our effort. These had nothing to do with which integration approach we chose. They were about whether our drafting and building process caught its own mistakes before they shipped.
