---
name: brd-analyzer
description: Extract structured, evidence-tagged business goals, requirements, scope, constraints, and actor roles from a BRD/PRD document. Use at the start of a UX engagement, before any other Discovery skill, whenever a new or updated BRD/PRD needs to be turned into structured project artifacts.
---

# BRD Analyzer

Root extraction skill for the UX Design Workflow System. Reusable across engagements — do not hardcode any project-specific fact into this file; all product content comes from the source document at run time.

## When to use

Invoke at the start of Discovery, or whenever the source BRD/PRD changes and downstream artifacts need to be regenerated.

## Inputs

- The project's BRD/PRD source document (path recorded in `project/project-context.md`).

## Preconditions

None — this is the root skill. If no BRD/PRD can be located, stop and report a blocking condition rather than inventing content.

## Processing steps

1. Read the full source document.
2. Extract, verbatim or near-verbatim, into separate artifact files (see Outputs):
   - Business goals (with IDs, as stated)
   - Functional and non-functional requirements (with IDs and priority, as stated)
   - In-scope / out-of-scope items
   - Constraints (budget, timeline, infrastructure, and any constraint implied by an NFR)
   - Actor roles implied by functional requirements (this is INFERENCE, not evidence — label it as such)
3. Tag every extracted item as **EVIDENCE** with a citation back to the specific source section/ID it came from. Never paraphrase in a way that changes a requirement's meaning.
4. If two requirements contradict each other, or a requirement is ambiguous enough to admit multiple readings, do not resolve it — flag it explicitly in the relevant output file and note it for the Consistency & Contradiction Checker / Human Approval Gate Manager.

## Outputs

Write to `project/artifacts/discovery/`:
- `business-goals.md`
- `requirements-register.md` (functional + non-functional)
- `scope.md`
- `constraints-register.md`
- `actor-register.md` (draft, INFERENCE-tagged)

## Validation requirements

- Every extracted item traces to a specific source section.
- No fabricated requirement, goal, or constraint not present in the source document.
- Contradictions are flagged, not silently resolved.

## Downstream consumers

Assumption Mapper, Stakeholder Analyzer, Risk & Dependency Mapper, all Define-phase skills.

## Human decision points

None required for a well-formed source document. A genuinely ambiguous or contradictory requirement is a `REQUIRES_HUMAN_DECISION` — log it via the Human Approval Gate Manager rather than guessing.

## Failure / blocking conditions

- Source document missing, unreadable, or empty → blocked, report to the user.
- Irreconcilable contradiction between two requirements → flagged, not auto-resolved.
