---
name: success-criteria-extraction
description: Convert a structured requirements artifact (from prd-brd-intake) into a measurable, testable success-criteria rubric spanning functional coverage, usability/heuristics, and business KPIs. Use this immediately after prd-brd-intake, whenever the user asks to "define success criteria," "what does done look like," "how do we validate this," or before any prototype-validator run — validation is meaningless without this rubric existing first. Do not use this skill to write design recommendations; it only defines how success will later be measured.
---

# Success Criteria Extraction

## Purpose

Requirements describe *what to build*. This skill defines *how you'll know the output is right*. Without this artifact, "validate the prototype" degenerates into subjective opinion. This rubric is what `prototype-validator` (skill 6) checks the HTML output against — treat it as a test spec, not a wishlist.

## Input

`requirements.json` from `prd-brd-intake`. Do not run this skill on a raw PRD directly — intake must happen first so criteria are grounded in the same structured facts, not a fresh re-reading of the source.

## Process

Build criteria in three layers. Every criterion must be **binary-checkable or scoreable** — if you can't imagine how someone would mark it pass/fail/score-it, rewrite it or drop it.

### 1. Functional criteria
Derive one criterion per `must`/`should` user flow in `requirements.json`. Example: "User can complete [flow name] in the prototype with no dead ends." Include priority inherited from the flow.

### 2. Usability / heuristic criteria
Apply standard heuristics (Nielsen's 10, WCAG AA basics) but only the ones relevant to the flows and personas present — don't paste a generic checklist. If a persona has a stated pain point (e.g., "gets overwhelmed by dense forms"), that becomes a specific, named criterion, not just a generic "usability" line.

### 3. Business criteria
Tie each `business_goal` to something *visible in a static/interactive HTML prototype* — a prototype can't prove a conversion lift, but it can prove the funnel/flow visibly supports the goal (e.g., "primary CTA for [goal] is reachable within N clicks from entry").

## Output schema (`success_criteria.json`)

```json
{
  "functional": [
    { "id": "F1", "criterion": "", "source_flow": "", "priority": "must|should|could" }
  ],
  "usability": [
    { "id": "U1", "criterion": "", "rationale": "" }
  ],
  "business": [
    { "id": "B1", "criterion": "", "source_goal": "" }
  ],
  "out_of_prototype_scope": [
    "Criteria that require live data/backend and cannot be validated in a static/interactive HTML prototype"
  ]
}
```

## Guardrails

- If a business goal genuinely can't be operationalized into a checkable criterion within an HTML prototype's limits (e.g., "increase retention"), don't force it — log it in `out_of_prototype_scope` instead of writing a vague, unmeasurable line.
- Keep criteria atomic — one claim per criterion. "Fast and accessible checkout" is two criteria pretending to be one.
- Don't invent criteria the PRD gives no basis for; every criterion should trace to a flow, persona pain point, or business goal already in `requirements.json`.

## Handoff

This artifact is consumed by `design-tokens-reconciler` (as context, not a constraint) and directly by `prototype-validator` later. State clearly which flows/goals had no derivable criteria, so the user can decide whether to manually add them.
