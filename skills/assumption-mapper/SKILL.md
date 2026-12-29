---
name: assumption-mapper
description: Classify every claim in the project's artifacts as EVIDENCE, INFERENCE, ASSUMPTION, UNKNOWN, or HUMAN DECISION REQUIRED, and produce the consolidated evidence log, assumptions register, and unknowns register. Use after BRD Analyzer (or any generator skill) produces new artifacts, before those artifacts are relied on by downstream work.
---

# Assumption Mapper

Central classification engine for the UX Design Workflow System's core operating principle: never present an assumption or inference as an established fact. Reusable across engagements — the classification logic is generic; it operates on whatever artifacts exist, not on hardcoded project content.

## When to use

After BRD Analyzer (or any other generator skill) produces or updates artifacts, before those artifacts are treated as reliable inputs elsewhere.

## Inputs

All Discovery artifacts generated so far (initially: `business-goals.md`, `requirements-register.md`, `scope.md`, `constraints-register.md`, `actor-register.md`).

## Preconditions

Upstream generator artifacts must exist at `GENERATED` status at minimum.

## Processing steps

1. Read every upstream artifact fully.
2. For every discrete claim, classify it into exactly one of:
   - **EVIDENCE** — explicitly stated in the source document.
   - **INFERENCE** — a reasonable conclusion drawn from evidence, but not itself stated.
   - **ASSUMPTION** — believed true but not established (including assumptions the source document itself states).
   - **UNKNOWN** — information needed but unavailable.
   - **HUMAN DECISION REQUIRED** — a decision that should not be made autonomously.
3. No claim may go unclassified. If a claim's classification is genuinely disputed or ambiguous, flag it for human arbitration rather than guessing.
4. Consolidate the ASSUMPTION items into an assumptions register, and the UNKNOWN items into an unknowns register.

## Outputs

Write to `project/artifacts/discovery/`:
- `evidence-log.md` — every claim, classified, with source citation
- `assumptions-register.md` — assumptions in play, with what's at risk if each is wrong
- `unknowns-register.md` — unresolved unknowns, to seed a future Research Planner run

## Validation requirements

Every claim in every upstream artifact appears in `evidence-log.md` exactly once, correctly classified. Nothing left unclassified.

## Downstream consumers

Research Planner, Risk & Dependency Mapper, Discovery Synthesizer, every Define-phase skill (via the evidence log), Consistency & Contradiction Checker.

## Human decision points

Arbitrate any claim whose classification is genuinely ambiguous or disputed.

## Failure / blocking conditions

Cannot run until the relevant upstream generator artifacts exist at `GENERATED` status or later.
