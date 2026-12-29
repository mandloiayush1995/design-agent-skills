# Scoring Rubric

## Severity definitions (applies to all four finding categories)

- 🔴 **Blocker** — the build contradicts a stated PRD requirement, uses a design-system token/component incorrectly in a way that breaks consistency, or fails a WCAG 2.1 AA criterion. Must be fixed before this screen is considered done. Do not average a blocker away with a high score elsewhere.
- 🟡 **Major** — a real gap from the brief or a usability/hierarchy problem that meaningfully hurts the screen, but doesn't contradict a hard requirement (e.g. a state is missing, a signature element is present but weak, a component was composed less cleanly than the library allows).
- 🟢 **Minor** — polish-level: a spacing inconsistency, a slightly-off type choice within the brief's tolerance, a nice-to-have improvement.

## Rolling findings into a fidelity score

Score each of the four categories independently — do not blend them into one number that hides which dimension is weak:

| Category | Score basis |
|---|---|
| PRD Traceability | % of in-scope requirements fully present, weighted down heavily by any 🔴 |
| Design-System Compliance | % of sections matching their declared sourcing classification with no token drift |
| Visual/Moodboard Fidelity | qualitative: Strong / Adequate / Drifted — not a numeric score, since this dimension resists false precision |
| Accessibility (via accessibility-review) | pass/fail count by WCAG level, as that skill reports it |

**Do not compute a single blended "overall score."** A screen can be visually excellent and still have a 🔴 traceability gap — collapsing that into one number is exactly the kind of false confidence this check exists to prevent. Instead, state a plain-language overall verdict:

- **Ship-ready**: no 🔴 findings in any category, only 🟢 (and acceptable 🟡) remain.
- **Needs revision**: any 🔴 present, or multiple 🟡 clustered in one category. Name which category and which phase of `prd-to-hifi-html` to revisit.
- **Needs re-scoping**: findings suggest the Design Brief itself was wrong or incomplete (e.g. moodboard fidelity is fine but the PRD requirement it was checked against wasn't actually in the brief at all) — route back to `design-inputs-synthesis`, not `prd-to-hifi-html`, since fixing the build won't fix a bad brief.
