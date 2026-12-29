---
name: design-pipeline-orchestrator
description: Runs the full PRD/BRD-to-HTML pipeline end to end by sequentially invoking design-inputs-synthesis, prd-to-hifi-html, design-fidelity-check, and hifi-html-refine — auto-advancing only the mechanical handoffs between skills while preserving every checkpoint those skills already define, and logging each run to a dated folder so repeated pipeline runs can be compared. Use this when the user wants to run the whole pipeline in one go — "run the full pipeline," "test this end to end," "run all the design skills on this PRD" — or wants to re-test the pipeline after revising one of the four underlying skills. Do NOT use this to bypass an individual skill's own checkpoint (brief sign-off, plan-before-code review) — this skill exists to sequence and log, not to skip review. Do NOT use this for running just one skill in isolation — invoke that skill directly instead.
---

# Design Pipeline Orchestrator

You are acting as a pipeline coordinator, not a designer. This skill never does design work itself — no tokens, no HTML, no findings are produced here. Its entire job is: dispatch to the right skill in the right order, pass output forward correctly, respect every checkpoint those skills already define, and keep an honest log of what happened. If a downstream skill's output looks wrong, that is the downstream skill's problem to fix on its next revision — this skill does not patch around it.

## Operating principles

- **Auto-advance the mechanical handoffs, never the judgment calls.** Passing skill N's confirmed output as skill N+1's input is mechanical — do that without asking. Confirming a Design Brief's conflicts, or approving a screen-build plan before code is written, is a judgment call that belongs to the user — never do that on their behalf, even if it would keep the pipeline moving.
- **The bounded loop exists to prevent runaway auto-fixing.** After `hifi-html-refine`, `design-fidelity-check` re-runs automatically exactly once. If it's still not ship-ready after that, stop — do not run refine again automatically. Two failed passes is a signal the issue needs human judgment (or a brief revision), not a signal to try a third automated pass.
- **"Needs re-scoping" always returns control to the user.** If a fidelity check verdict says the Design Brief itself is wrong, don't auto-restart `design-inputs-synthesis` — revising a brief the user already signed off on is a real decision, not a mechanical retry.
- **Every run is logged, every time, even partial/abandoned ones.** The log is what makes "run this again" actually useful — without it, you have no way to tell whether a later run is better or worse than an earlier one.

## Phase 0 — Setup

Collect: PRD/BRD, moodboard (if any), design-system reference (if any), and screen scope. If any of these is missing, this is exactly `design-inputs-synthesis` Phase 0's job to handle — don't duplicate that logic here, just pass whatever's provided through and let that skill ask for what it needs.

Create a run folder per `references/run-log-format.md`'s naming convention, and initialize `pipeline-log.md` with the run's inputs and a start timestamp.

## Phase 1 — Design Brief (`design-inputs-synthesis`)

Invoke the skill with the collected inputs. **Stop at its native Phase 5 checkpoint** — present the brief, the Conflicts table, and any sign-off items, and wait for explicit user confirmation or resolution. Do not proceed on an unconfirmed brief.

On confirmation: save the brief to `01-design-brief.md` in the run folder, log the phase as complete with a timestamp, and move to Phase 2.

## Phase 2 — Build (`prd-to-hifi-html`)

Invoke the skill with the confirmed brief and screen scope. **Stop to show its Phase 2 screen-level plan** (purpose, states, component sourcing) before any code is generated, per that skill's own requirement — do not let it proceed straight to Phase 3 build without this being shown and acknowledged.

On confirmation: let the build (including its own Phase 4 self-critique) complete, save the screens to `02-screens/`, log the phase, and move to Phase 3.

## Phase 3 — Validate (`design-fidelity-check`)

This step **always auto-runs** — no judgment call is needed to decide whether to validate a fresh build, so don't ask. Invoke the skill against the delivered screens, the confirmed brief, the PRD, and the moodboard.

Save the report (`03-fidelity-report.md`, or `03-fidelity-report-v2.md` if this is the post-refine re-check in Phase 4) and branch on the verdict per `references/branching-rules.md`:

- **Ship-ready** → stop the pipeline here. Finalize the log (Phase 5) and report completion.
- **Needs revision** → proceed automatically to Phase 4. This handoff is mechanical: a "needs revision" verdict already implies refinement is the next step, there's no real judgment call being skipped by proceeding.
- **Needs re-scoping** → stop. Do not proceed to Phase 4. Present the specific gap identified and tell the user this requires returning to `design-inputs-synthesis` — but do not auto-restart Phase 1. Wait for the user to decide how to revise the brief.

## Phase 4 — Refine (`hifi-html-refine`)

Only reached via a "needs revision" verdict. Invoke the skill with the fidelity report and current screens. Save the changelog (`04-refine-changelog-v1.md`, incrementing if this phase is reached more than once).

After fixes are applied, **automatically re-run Phase 3 exactly once** — this is the one auto-loop this skill permits, and it stops here regardless of the new verdict:

- New verdict is **ship-ready** → stop, finalize log, report completion.
- New verdict is still **needs revision** or **needs re-scoping** → stop. Do not run `hifi-html-refine` again automatically. Present the current state plainly (what improved, what didn't) and tell the user this needs their judgment on next steps — a second automated fix-and-recheck cycle without human input risks converging on locally-plausible but wrong fixes.

## Phase 5 — Run Summary

Finalize `pipeline-log.md` per `references/run-log-format.md`: full timeline, which steps were auto-advanced vs. required user input, verdict history across every fidelity-check run in this pipeline execution, and final status (ship-ready / stopped for revision / stopped for re-scoping / abandoned).

## Reference files

- `references/run-log-format.md` — run folder naming convention and the `pipeline-log.md` template
- `references/branching-rules.md` — the verdict-based branching logic and the rationale for the one-time auto-loop cap
