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

This submission documents two related pieces of work from a single project. The work covers an architecture decision under review, and the operational infrastructure used to review it. Before any specific work is described, the architecture decision's own analysis of consequences set out what was expected. Two structurally different integration approaches were compared. Each carries a distinct benefit-and-cost profile. One approach avoids requiring a separately deployed external service. Its cost is only partial feature coverage, until certain capabilities are extended to match. The other approach grants full access to the external service's documented feature surface. Its cost is requiring that service to already be deployed and reachable on its own. Both approaches carried an unresolved risk. Neither one settles how the project manages authentication and credentials. Choosing between them was expected to change how urgently that risk needed attention, not remove it. A further expected reward involved the actual cost difference between the two approaches, in terms of new dependencies required. That difference was expected to be smaller than it first appeared. Confirming this reward required committing to one approach first, then checking the result directly. What follows describes the methodology used to reach and review that decision. It covers the pain points the work addressed, and what the work got right and wrong along the way. It also covers the mitigations applied and the risks that surfaced. It closes with what actually happened against these expectations.

## 2. Our Methodology and Goals

The project's decision record states its underlying goal. It sought to settle how the project's tools reach the state of the external gateway service they depend on. That choice is between two structurally different integration mechanisms, and it determines every downstream dependency and tool implementation. The methodology applied to reach that goal was a gated review. It ran through Claude Code's subagent-dispatch mechanism, a registry of named agent definitions invoked as needed. The decision record was drafted, then passed through a dedicated verification gate. That gate's only job was source-grounding: confirming that every cited claim was actually present, in the form claimed, on the page it cited. That gate was deliberately designed to re-verify every claim from scratch on each round, rather than carry forward trust from a prior round's corrections. This design choice let later rounds catch problems that earlier rounds missed, even though earlier rounds worked from the same drafts.

A second goal, distinct from the decision itself, was keeping the automated review mechanism able to run at all. When part of that mechanism failed outright, the applied methodology was root-cause comparison, not acceptance of the first plausible explanation. The failing components were compared field-by-field against components already working correctly in the same environment. This comparison continued until it identified the actual point of difference, rather than stopping at a symptom-level fix.

Evidence for a broader statement of project goals beyond these two is not present in the reviewed record. A broader statement of this kind describes what the finished product was ultimately meant to deliver to an end user. Only two goals are documented: the goal stated within the decision record itself, and the goal of keeping the review mechanism operable.

## 3. What Are Some User Pain Points Addressed

The reviewed record does not describe pain points from an end user's perspective -- no user complaint, survey, or external report is documented. What is documented are two problems internal to the delivery process itself that the work addressed.

The first was a hard blocker. Two components the automated review process depends on failed to invoke at all. Each returned a generic "not found" error with no indication of the missing field causing it. Every review step that needed either component was blocked until this was resolved.

The second was a standing risk to decision quality. A decision record moving through review carried claims attributed to source pages. On inspection, those pages did not actually say what was claimed. Left unaddressed, this is a pain point for anyone who later relies on the record as an accurate account of its cited sources.

Beyond these two, the evidence log does not document a broader set of user-facing pain points. This section is limited to what the log actually records, rather than extending the claim further.

## 4. What AI Agent Did Correctly and What AI Agent Did That Failed and Why

What worked: for the infrastructure failure, comparing the failing files' configuration against files already working correctly in the same environment isolated the actual missing field. This comparison found the field within one diagnostic pass. For the decision record, the verification gate re-checked every claim from scratch on every round, rather than trusting earlier corrections. This habit is exactly what let it catch problems in later rounds that survived earlier rounds undetected. One case involved a claim whose underlying conclusion was directionally correct, but whose specific cited source was still wrong.

What failed, and why: the first attempted fix for the infrastructure failure placed suffixed copies of the components into a different registry location. This fix was based on a hypothesis -- a symlink or registry-scope mismatch -- that turned out wrong. It consumed a step and did not fix dispatch. Diagnosing the actual field-level cause required abandoning that hypothesis and comparing configurations directly. A separate finding made this harder: Claude Code's own `/agents` custom-subagent management interface was not available at the time to inspect the registry directly.

For the decision record, four full rounds of correction were not enough to reach a final verdict. This was not because the same problem kept recurring uncorrected -- each round's specific finding was fixed. The real cause was different: fixing one round's problem did not guarantee the next round stayed clean. A one-word transcription slip was introduced while fixing an earlier finding. A claim that was a paraphrase dressed up as an exact quote was not caught until the fourth pass, despite three prior rounds of review. The record's revise budget was exhausted with the decision still unresolved. This shows that a single round's correct fix does not by itself establish that the overall artifact is clean.

## 5. What Are Some Mitigations We Took

For the infrastructure failure, the immediate mitigation was adding the missing configuration field to both affected components and committing that fix. The same field was also missing from the specification used to generate this class of component in the first place. A second mitigation addressed that source directly: the generation instructions were edited to list the missing field first among required fields. The generator's own audit checklist was also edited to check for that field explicitly. The same defect does not reproduce in future output from that generator. Both corrections were independently confirmed afterward by direct comparison against the committed changes, rather than accepted on the strength of a fix described as done. One contextual claim from the investigation was not independently confirmable. It was noted as unconfirmed, rather than asserted as fact.

For the decision record, the applied mitigation was procedural rather than a content edit. The record's findings section was extended to document all four rounds of correction in full. Its status was deliberately left unresolved, rather than advanced past a pass-or-fail verdict. The revise budget was spent, but the record was held in place rather than forced through the gate. This holding action is itself the mitigation. It stops an artifact with a recent history of source-fabrication problems from advancing on the strength of several revisions alone.

## 6. What Are Some Risks Involved

The dominant risk this work surfaced was source fabrication in AI-assisted drafting. Claims were attributed to a source page that, on inspection, did not actually support them. This took three forms. Invented wording never present on the page was one. Misattribution to the wrong section of a real page was another. A paraphrase presented as an exact quote was the third. This was not a single incident. Six distinct instances of it were caught across four independent verification rounds. Some instances survived one round's correction, only to be caught fresh in a later round's re-verification of the same claim.

The decision record was held rather than advanced, so this risk did not propagate past the gate built to catch it. The record also remains open. The architecture choice it was meant to settle is still unresolved, along with the authentication questions that choice was expected to make load-bearing. The risk of an unresolved decision continuing to block downstream work remains open. It was only prevented from being closed over with an unverified record.

A second, smaller risk is procedural. The infrastructure investigation left behind an artifact of its own abandoned hypothesis: untracked copies of the affected components sitting in a separate registry location. These copies no longer serve a purpose, and remain in place. This is a lower-severity gap in the change's own hygiene, disclosed here rather than omitted.

## 7. Conclusion

In actual outcome, the benefit realized was narrower than the architecture decision's original benefit-and-cost comparison anticipated. The process did not resolve which integration approach to take. Instead, the actual benefit delivered was twofold. First, a review process refused to let an unverified decision advance. Second, an infrastructure fix was applied at both the immediate point of failure and its generating source, so the same defect does not recur. The actual cost was a decision left open past its expected review budget. A second cost was small: a disclosed hygiene gap left uncleaned from the investigation that produced the infrastructure fix.

The actual risk-and-reward balance also diverged from what was expected going in. The introduction's expected risk was architectural: an unresolved authentication question that either integration option leaves open, regardless of which one was chosen. The risk that actually materialized during this work was different in kind. It was a repeated pattern of source fabrication inside the drafting process itself, caught six times across four rounds. This replaced the single unresolved architectural risk anticipated at the outset. The reward that materialized was also different. The introduction expected a smaller-than-assumed dependency delta between integration options, but that reward was never reached, because no option was chosen. The reward that actually appeared was a verification gate that kept catching new instances of the same problem, after earlier instances were fixed. This kept an unverified record from being mistaken for a settled one.

The gap between what was expected and what actually happened is therefore this. The introduction framed risk and reward around an architectural choice between two integration mechanisms. The assembled evidence shows the process never reached that choice at all. A different and more immediate risk occupied all four available rounds of review: source fabrication within the drafting process. This left the original architectural risk exactly where it started, unresolved.
