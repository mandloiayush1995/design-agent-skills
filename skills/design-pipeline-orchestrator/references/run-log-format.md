# Run Log Format

## Folder naming convention

```
/runs/YYYY-MM-DD_<product-slug>[_vN]/
  01-design-brief.md
  02-screens/
  03-fidelity-report.md          (or 03-fidelity-report-v2.md after a refine loop)
  04-refine-changelog-v1.md      (only if Phase 4 was reached)
  pipeline-log.md
```

- `<product-slug>`: short kebab-case name from the PRD (e.g. `acme-sustainability-dashboard`).
- Append `_vN` to the folder itself only when deliberately re-running the *entire* pipeline against the same PRD/moodboard (e.g. after revising one of the 4 skills, to compare outcomes) — not for the internal refine loop, which stays inside one run folder.

## `pipeline-log.md` template

```markdown
# Pipeline Run: [Product Name]
**Started:** [timestamp]  **Status:** [in progress / ship-ready / stopped for revision / stopped for re-scoping / abandoned]

## Inputs
- PRD: [filename]
- Moodboard: [N images / none provided]
- Design system: [filename / none provided]
- Screen scope: [list]

## Timeline

| Phase | Skill | Result | Auto-advanced or user input? | Timestamp |
|---|---|---|---|---|
| 1 | design-inputs-synthesis | Brief confirmed, 5 conflicts resolved | User input (sign-off) | |
| 2 | prd-to-hifi-html | 2 screens built | User input (plan approval) | |
| 3 | design-fidelity-check | Needs revision — 10 findings, 3 blockers | Auto (always runs) | |
| 4 | hifi-html-refine | 10/10 addressed | Auto (mechanical handoff from verdict) | |
| 3b | design-fidelity-check (re-check) | Ship-ready | Auto (capped loop, 1 of 1) | |

## Verdict History
[Every fidelity-check verdict in order, so a later run can be compared against this one]

## Final Status
[Plain statement of where this run ended and why]
```

## Why this matters for repeated testing

Without a persistent log, "run the pipeline again" produces a new conversation with no memory of the last one — you can't tell if a skill revision made things better, worse, or just different. With this log, two run folders for the same PRD (e.g. before/after revising `prd-to-hifi-html`'s color-token guidance) can be diffed directly: did the same class of finding recur, or is a category of blocker gone entirely.
