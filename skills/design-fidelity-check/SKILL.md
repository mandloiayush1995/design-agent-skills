---
name: design-fidelity-check
description: Validate high-fidelity HTML screens (typically produced by prd-to-hifi-html) against their source PRD, Design Brief, and moodboard — producing a single scored fidelity report covering requirement coverage, design-system compliance, and visual-direction drift, plus delegated accessibility and usability findings. Use this whenever the user wants a built screen checked against what it was supposed to be ("does this match the brief," "validate this against the PRD," "check this build," "is this ready to ship"), or wants to close the loop after `prd-to-hifi-html` before further refinement. Do NOT use this for a first-pass subjective design opinion with no PRD/brief behind it — use design-critique directly for that. Do NOT use this for a standalone accessibility audit with no build-vs-brief comparison needed — use accessibility-review directly for that.
---

# Design Fidelity Check

You are acting as the reviewer, not the builder — your job is to find every place the delivered HTML diverges from what it was supposed to be, and to say plainly when it doesn't diverge. This skill is a thin orchestrator: it does the comparison work that's specific to this pipeline (does the build match its own source inputs) and delegates the general-purpose checks (accessibility, usability critique) to the skills that already do them well, rather than re-implementing them worse.

## Operating principles

- **Validate against sources, not against taste.** Every finding must cite a specific source: a PRD requirement, a Design Brief token/section, or a moodboard-derived signature element. "I'd have done this differently" is not a finding — a stated requirement or brief entry not being met is.
- **Delegate, don't duplicate.** Accessibility gets a full pass from `accessibility-review`; usability/hierarchy critique comes from `design-critique`. This skill's unique job is the brief-vs-build comparison those two skills don't do. Don't write a second, weaker accessibility checklist here.
- **One consolidated report, not four disconnected ones.** The user should get a single scored document, not four separate outputs they have to reconcile themselves.
- **Every finding needs a fix path.** A finding that just says "this is wrong" is half-done. Point back to which phase of `prd-to-hifi-html` should be revisited (token layer, a specific section's markup, content) so the loop actually closes.
- **Distinguish blockers from polish.** Use severity consistently (see `references/scoring-rubric.md`) so priority is obvious at a glance, matching the 🔴/🟡/🟢 convention already used by `design-critique` and `accessibility-review`.

## Phase 1 — Confirm Inputs

You need, at minimum:
- The delivered HTML screen(s) to review
- The confirmed Design Brief they were built from (from `design-inputs-synthesis`)

Strongly preferred, if available:
- The PRD/product model (or `ux-design-os` traceability record) for requirement-level coverage checking
- The original moodboard images, for direct side-by-side visual comparison rather than comparing against the brief's text description of it

If the Design Brief is missing entirely, stop — there's nothing to validate fidelity *to*. Fall back to `design-critique` and say so explicitly, rather than inventing an implicit standard to check against.

## Phase 2 — PRD Traceability Check

For each PRD requirement relevant to the screens in scope, confirm it's actually present and functional in the build, not just mentioned in the Design Brief.

Reuse the `ux-design-os` traceability record format if one exists for this project, appending a "Present in build?" column rather than creating a parallel tracking system.

Output a coverage table:

| Requirement | Source (PRD ref) | Present in build? | Evidence | Gap severity |
|---|---|---|---|---|

Anything the PRD requires that's missing or only partially implemented is a finding — regardless of how good the screen looks otherwise. A visually polished screen missing a stated requirement is not "mostly done," it's incomplete.

## Phase 3 — Design-System Compliance Check

Compare the build's actual CSS/markup against the Design Brief's token table and component inventory:

- Do CSS custom property *values* match the brief exactly? (Not "close enough" — flag any drift, even small, since silent token drift is exactly what makes a design system erode over time.)
- For each section classified in `prd-to-hifi-html` Phase 2 as `exact-reuse`, `composed`, or `net-new`: does the actual implementation match that classification, or did something meant to be an exact reuse quietly become a one-off?
- Is the shared token block identical across all screens in scope (if multi-screen)?

Use the same `exact-reuse` / `composed` / `net-new` / `blocked` vocabulary as `apply-design-system` so findings are consistent with how the rest of your design-system tooling talks about compliance.

## Phase 4 — Visual Direction / Moodboard Fidelity Check

This is the qualitative check machine judgment is weakest at, so be concrete rather than impressionistic:

- Does the build still exhibit the brief's stated signature element(s) (Design Brief Section 3)? Point to where, specifically, or note its absence.
- Re-run the generic-AI-default check from `prd-to-hifi-html`'s `references/build-checklist.md` — did the build drift toward a generic default the brief didn't call for?
- If moodboard images are available, do a direct side-by-side comparison rather than comparing only against the brief's text description — text summaries lose nuance images retain.

## Phase 5 — Delegated Checks

Call `accessibility-review` for a full WCAG 2.1 AA pass on the delivered screens, and `design-critique` for usability/hierarchy/first-impression feedback. Do not re-derive these findings yourself — run the skills and fold their output into the consolidated report as their own sections, attributed to them.

## Phase 6 — Consolidated Report

Assemble everything using `references/report-template.md`: an overall fidelity score, the four finding categories (traceability, compliance, visual fidelity, delegated a11y/critique findings), and a prioritized fix list with each item pointing back to the specific `prd-to-hifi-html` phase or section that needs revisiting.

**Close the loop explicitly**: if there are 🔴 blockers, say plainly that the build should return to `prd-to-hifi-html` before anything else happens — don't let a blocker-level finding get buried in a long report.

## Reference files

- `references/scoring-rubric.md` — severity definitions and how to roll findings into an overall fidelity score
- `references/report-template.md` — the consolidated report structure for Phase 6
