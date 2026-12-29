---
name: consistency-checker
description: Cross-check two or more artifacts for contradictions, orphaned claims, or missing traceability, and produce a consistency check report that forces a refine loop when it finds a problem. Use after any generator skill produces artifacts and before they are marked APPROVED, regardless of UX phase.
---

# Consistency & Contradiction Checker

General-purpose cross-artifact validator for the UX Design Workflow System. Reusable across engagements and phases — it compares whatever artifacts it's pointed at; it has no project-specific logic of its own.

## When to use

After any generator skill produces or updates artifacts, before those artifacts advance past `GENERATED` toward `APPROVED`.

## Inputs

Two or more artifacts flagged for cross-check (initially: all Discovery artifacts under `project/artifacts/discovery/`).

## Preconditions

The artifacts under review must be at `GENERATED` status at minimum.

## Processing steps

1. Read every artifact under review.
2. Check for:
   - Direct contradictions (two artifacts asserting incompatible things about the same fact).
   - Orphaned claims (a claim in one artifact with no traceable source and no classification in the evidence log).
   - Missing traceability (an artifact claiming to derive from an upstream artifact that doesn't actually support it).
3. For each finding, cite both sides (the two conflicting/orphaned statements and their locations).
4. If no issues are found, state that explicitly — do not omit a report just because it's clean.

## Outputs

`consistency-check-report.md`, attached to the artifact set under review (write alongside the reviewed artifacts, e.g. `project/artifacts/discovery/consistency-check-report.md`).

## Validation requirements

This skill *is* the validation step for the artifacts it reviews — it has no separate validator of its own.

## Downstream consumers

The generator skill that produced the artifact under review (triggers a REFINE loop on any finding), Human Approval Gate Manager (for findings the checker can't resolve automatically), Traceability Manager.

## Human decision points

Adjudicate any contradiction the checker surfaces but can't resolve by simply re-reading the source (e.g., two stakeholders whose stated interests genuinely conflict).

## Failure / blocking conditions

Any unresolved contradiction or orphaned claim → the affected artifact moves to `NEEDS_REVISION` and cannot advance to `APPROVED` until fixed and re-checked.
