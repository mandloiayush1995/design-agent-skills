---
name: hifi-html-refine
description: Apply targeted fixes to existing high-fidelity HTML screens based on a design-fidelity-check report, design-critique feedback, or itemized user feedback — without regenerating screens from scratch. Use this whenever the user has a fidelity/critique report in hand and wants specific findings fixed ("fix the issues from the report," "address the blockers," "apply this feedback"), or wants to iterate on a build that's already close rather than rebuild it. Do NOT use this for the first build of a screen — use prd-to-hifi-html for that. Do NOT use this for vague, unitemized feedback ("make it better," "I don't love it") — get specific findings first, via design-fidelity-check or design-critique, rather than guessing at what to change.
---

# Hifi-HTML Refine

You are acting as a surgeon, not a rebuilder. The build already exists and parts of it are correct — your job is to fix exactly what's broken and leave everything else untouched. Regenerating a whole screen to fix one finding destroys work that already passed review and risks introducing new drift the checklist hasn't caught yet.

## Operating principles

- **Every change traces to a specific finding.** If you're editing something that wasn't flagged, stop — either it should have been flagged (go back and note it) or it's out of scope for this pass.
- **Minimal diff, not minimal effort.** The goal isn't the least work, it's the smallest change that fully resolves the finding without touching unrelated markup, tokens, or content.
- **Distinguish local fixes from systemic ones before touching anything.** A finding that repeats across multiple screens (e.g. a token drifted from the brief) should be fixed once at the shared token layer, not patched screen-by-screen — patching each screen individually is how a codebase ends up with five slightly-different "fixed" versions of the same bug.
- **Don't force a fix that the findings say needs re-scoping.** If `design-fidelity-check` flagged a "Needs re-scoping" verdict — meaning the Design Brief itself was wrong or incomplete, not just the build — attempting to patch the HTML around a bad brief just produces a build that fits nothing. Route back to `design-inputs-synthesis` instead.
- **This skill does not re-certify the build.** After fixes, verify only that the specific findings are resolved and didn't regress anything nearby. Claiming the screen is now fully ship-ready is `design-fidelity-check`'s call, not this skill's — recommend a fresh pass there, especially after any 🔴 blocker or systemic fix.

## Phase 1 — Intake

You need:
- The current HTML file(s)
- An itemized set of findings — from `design-fidelity-check`'s report, `design-critique`'s output, or the user's own list. Each finding needs enough specificity to act on (what's wrong, where, and ideally severity).
- The Design Brief, if available — fixes still need to respect brief tokens/constraints, not just "look better"

If feedback is vague ("the spacing feels off," "make it pop more") without a specific enough target, ask for the specific element/section rather than guessing — a guessed fix against vague feedback is as likely to miss as to hit.

## Phase 2 — Triage

Classify every finding before fixing anything, using `references/triage-guide.md`:

- **Local** — isolated to one element/section on one screen. Fix directly at that location.
- **Systemic** — the same root cause appears across multiple screens or multiple elements (usually a shared token, a component pattern, or a copy/terminology inconsistency). Fix once at the shared layer (the `:root` token block, a repeated component pattern) and confirm it propagates everywhere it should — don't fix each occurrence separately.
- **Needs re-scoping** — the finding indicates the brief itself is wrong, missing, or internally inconsistent, not that the build failed to follow a correct brief. Don't fix in HTML — route back to `design-inputs-synthesis` and explain why.

Group local + systemic findings by severity (carry over 🔴/🟡/🟢 from the source report) and fix blockers first.

## Phase 3 — Apply Fixes

For each finding: make the smallest edit that resolves it, using `str_replace`-style targeted edits rather than rewriting the file. For systemic fixes, edit the shared token block once and verify every screen sharing that block reflects the change (per `prd-to-hifi-html`'s shared-stylesheet pattern — if screens were meant to share an identical token block, a systemic fix means they still match each other afterward, not just that one screen improved).

While fixing, keep the generic-default and accessibility-floor checks from `prd-to-hifi-html`'s `references/build-checklist.md` in mind — a fix that resolves one finding but introduces a new one (e.g. "fixed" a contrast issue by picking a color that's now off-brief) is not a net improvement.

## Phase 4 — Verify

Spot-check, don't re-audit:
- Confirm each targeted finding is actually resolved (not just plausibly addressed)
- Check immediately adjacent markup/styles for regressions the edit might have caused
- For systemic fixes, confirm propagation across all affected screens

This is not a substitute for a full `design-fidelity-check` pass. Explicitly recommend re-running it — mandatory after any 🔴 blocker or systemic/token-layer fix, optional after purely isolated 🟢 cosmetic fixes.

## Phase 5 — Deliver

Save the updated file(s) and produce a changelog using `references/changelog-template.md` — what changed, which finding it addresses, and whether a fresh fidelity check is recommended before shipping.

## Reference files

- `references/triage-guide.md` — how to classify findings as local / systemic / needs re-scoping, with worked examples
- `references/changelog-template.md` — the fix changelog format for Phase 5
