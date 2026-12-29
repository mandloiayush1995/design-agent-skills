# Branching Rules

## Verdict → action mapping

| Verdict from design-fidelity-check | Action |
|---|---|
| Ship-ready | Stop pipeline. Finalize log as complete. |
| Needs revision | Auto-advance to hifi-html-refine (mechanical — no judgment skipped). |
| Needs re-scoping | Stop pipeline. Do not touch the build. Route back to design-inputs-synthesis, but wait for the user to actually revise the brief rather than auto-restarting Phase 1. |

## Why "needs revision" auto-advances but "needs re-scoping" doesn't

A "needs revision" verdict means: the brief was right, the build has fixable execution bugs. Running `hifi-html-refine` next isn't a judgment call — it's the only sensible next step once that verdict is reached, so asking "should I run refine now?" would just add friction without protecting against a real risk.

A "needs re-scoping" verdict means: the brief itself was incomplete or wrong. Revising a brief the user already signed off on is a substantive decision — it might mean going back to the moodboard, reinterpreting a PRD requirement, or accepting a gap as out of scope. That's not mechanical, so it stays a stop.

## Why the refine→re-check loop is capped at exactly one automatic pass

Auto-running `hifi-html-refine` → `design-fidelity-check` → `hifi-html-refine` → `design-fidelity-check` indefinitely risks a specific failure mode: each refine pass optimizes against the *previous* report's specific findings, without anyone checking whether the fixes are converging toward a genuinely better screen or just toward "no longer flagged by this particular check." Two consecutive "needs revision" verdicts on the same build is a signal that either:

- the findings are more structurally entangled than isolated fixes can resolve (a real design problem, not a checklist item), or
- the fidelity check and the refine pass are talking past each other (a finding is being "fixed" in a way that doesn't actually address root cause)

Either way, that's exactly the situation that needs a human looking at both reports side by side — not another automated pass. One auto-loop captures the common case (a build has a clear, fixable defect list and one refine pass resolves it, matching the actual test run this pipeline was built from) without risking a runaway cycle in the uncommon case.

## What "stop" means in practice

Stopping never means silently ending the conversation — it means presenting the current state (what's been produced so far, what the last verdict said, why this needs the user's input) and waiting. The pipeline can always be resumed from wherever it stopped once the user provides the needed decision.
