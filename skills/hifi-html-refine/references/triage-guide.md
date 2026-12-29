# Triage Guide

Used in Phase 2 of `hifi-html-refine` to classify findings before fixing anything.

## Local
The root cause is contained to one place. Fixing it there fully resolves it.

- *Example*: "Submit button on the Checkout screen has insufficient contrast" — one button, one screen. Fix the specific element.
- *Example*: "Empty state on the Reports screen is missing" — a single missing state on a single screen.

## Systemic
The same root cause produces the finding in more than one place, even if the fidelity report listed it as separate line items per screen.

- *Example*: "Primary button color doesn't match brief" flagged on 3 of 5 screens — almost certainly one wrong value in the shared `--color-primary` token, not three independent mistakes. Fix once at the token layer; confirm all 5 screens (not just the 3 flagged — the other 2 may share the same wrong value and just not have been checked yet) reflect the corrected value.
- *Example*: "Card padding inconsistent" across multiple screens — check whether they're using the same `--space-*` variable incorrectly, or literally hand-authored inconsistent values that never should have diverged from the shared scale in the first place. Either way, converge them to one shared value rather than fixing each screen's number independently.
- *Example*: A terminology mismatch ("Workspace" in the UI vs. "Project" in the PRD/IA) appearing on several screens — fix the copy source of truth, then propagate, not patch each screen's wording separately.

**Tell** for systemic vs. coincidentally-similar-local: ask whether fixing the shared layer would resolve every instance simultaneously. If yes, it's systemic. If each instance has a genuinely different cause that happens to look similar, they're separate local fixes — don't force a shared-layer fix where the underlying causes actually differ.

## Needs re-scoping
The finding isn't a build defect — it's evidence the Design Brief was incomplete, wrong, or the PRD/moodboard/design-system inputs were never actually reconciled for this case.

- *Example*: `design-fidelity-check` PRD traceability found a requirement with no coverage anywhere in the brief at all (not just missed in the build) — the brief never accounted for it. Building it into HTML now means inventing tokens/patterns ad hoc, defeating the purpose of having a brief. Route back to `design-inputs-synthesis`.
- *Example*: A moodboard-fidelity finding says the build has drifted toward generic, but on inspection the brief's own "signature element" description was too vague to build from consistently — the build didn't fail the brief, the brief failed to specify. Revise the brief, not just the HTML.

When in doubt between "systemic build fix" and "needs re-scoping," ask: would fixing this in code make the HTML match the brief, or would it require deciding something the brief never decided? The former is systemic; the latter is re-scoping.
