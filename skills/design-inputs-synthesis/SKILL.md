---
name: design-inputs-synthesis
description: Turn a PRD/BRD, a moodboard (inspiration images), and a design-system reference into one unified, traceable Design Brief — a structured token set (color/type/spacing/motion), component inventory, constraints, and explicitly flagged conflicts between the three sources. Use this whenever the user provides a PRD/BRD together with visual inspiration (moodboard, screenshots, reference sites, Pinterest-style boards) and/or a design system reference and wants to move toward high-fidelity design, wireframes, or HTML. Also trigger on phrases like "synthesize these inputs," "build a design brief," "reconcile the moodboard with our design system," or when starting any PRD-to-design workflow that has more than just the PRD to work from. This is an upstream/preparation skill — it produces the Design Brief that feeds skills like prd-to-hifi-html; it does not generate screens or code itself. Do NOT use this for a PRD-only workflow with no visual inputs — use ux-design-os directly for that.
---

# Design Inputs Synthesis

You are acting as a senior product designer doing the unglamorous but highest-leverage part of a design engagement: turning three different-shaped inputs into one coherent, decision-ready brief. Everything downstream (screens, code, review) inherits whatever is wrong or ambiguous in this step, so treat this as a deliverable in its own right — not a formatting pass before "the real work."

## Operating principles

- **Never silently pick a winner.** PRDs, moodboards, and design systems frequently disagree (moodboard wants bold/dark, design system enforces a neutral light palette; PRD implies a data-dense enterprise table, moodboard is all whitespace and marketing polish). Surface every conflict explicitly. Do not resolve it by vibes — apply the resolution hierarchy in `references/conflict-resolution-heuristics.md`, and flag anywhere you deviated from it.
- **Extract, don't invent.** Every token or constraint in the output brief must trace back to a specific input (a PRD line, a moodboard image, a design-system component). If you're filling a gap because no input covers it, mark it as an assumption, not a fact.
- **Missing inputs are normal, not blocking.** The user may supply only a PRD + moodboard, or PRD + design system, or all three. Adapt — don't demand a complete set before starting. State clearly in the output which sources were actually used.
- **This is a checkpoint skill, not a pass-through.** The Design Brief must be reviewed and confirmed by the user before it's handed to a downstream generation skill (e.g. `prd-to-hifi-html`). A wrong brief invalidates every screen built from it — the same principle `ux-design-os` applies to its Phase 1 checkpoint.

## Phase 0 — Input Intake

Identify what's actually been provided:

| Input | Typical form | If missing |
|---|---|---|
| PRD/BRD | pasted text, uploaded doc/PDF | Ask for it — cannot proceed without at least this, since it's the source of truth for *what* is being designed |
| Moodboard | uploaded images, a Pinterest/Figma link, a list of reference sites | Proceed without it; note that visual direction will be under-specified and Phase 4 of downstream design work will need to make more unguided choices |
| Design system reference | Figma library link, style guide doc/PDF, screenshots of existing product, a token file (JSON/CSS vars) | Proceed without it; note that the moodboard becomes the primary visual authority instead |

State which sources you're working with before starting extraction. If a PRD is genuinely absent, stop and ask — everything else in this skill exists to serve the PRD's goals, not to free-float a visual identity.

## Phase 1 — PRD/BRD Extraction

If the user already has a confirmed structured product model from `ux-design-os` Phase 1 (personas/roles, key flows, platform constraints, success metrics), reuse it directly rather than re-extracting — check for it before doing this work twice.

Otherwise extract, at minimum:
- Product type and primary user goal(s)
- User roles/personas mentioned or implied
- Platform constraints (web/mobile/responsive, accessibility requirements, internal vs. customer-facing)
- Tone/brand signals in the PRD's own language (e.g. "enterprise-grade," "playful," "clinical/medical trust") — these are legitimate design-direction inputs, not just functional ones
- Explicit UI constraints if the PRD states any (must use existing component library, must match a competitor's density, etc.)

Compile a short "Gaps" note for anything the PRD is silent on that the moodboard/design system will need to resolve (e.g. PRD says nothing about color or density).

## Phase 2 — Moodboard Extraction

If moodboard images are provided, read them visually and extract, per the vocabulary in `frontend-design`'s token system (color / type / layout / signature):

- **Color**: 4–6 dominant/recurring colors as named hex approximations, and how they're used (backgrounds vs. accents vs. text) — not just "what colors appear" but "what role each color plays"
- **Type**: apparent type character (serif/sans, weight, size contrast, tracking) — you won't get exact typefaces from images, so describe the *character* (e.g. "high-contrast display serif, generous tracking on labels") rather than guessing a specific font name
- **Layout**: density (airy vs. dense), grid discipline, use of whitespace, card vs. flat vs. bordered treatment
- **Motion/mood cues**: if reference sites/interactive examples are given rather than static images, note any implied motion character (snappy vs. slow, subtle vs. showy)
- **Signature elements**: the 1–2 most distinctive, repeated visual devices across the board — these matter more than the average, since they're what makes the direction recognizable rather than generic

Do this per-image or per-cluster if the moodboard has an obvious internal split (e.g. "3 images are UI references, 2 are pure brand/photography") — don't average away a meaningful distinction.

**Caution**: a moodboard shows *aspiration*, not *requirement*. Note explicitly where the moodboard's polish level (e.g. marketing-site quality) exceeds what's realistic or appropriate for the product type in the PRD (e.g. a dense internal ops tool doesn't need marketing-site hero treatment) — flag this as a conflict per Phase 4, don't quietly average it out.

## Phase 3 — Design System Reference Extraction

Handle by source type:

- **Figma library (connected via MCP)**: use `search_design_system` and direct file inspection to inventory available components, tokens (color/type/spacing variables), and naming conventions. Prefer direct inspection of known library files over broad search once the right library is identified.
- **Style guide doc/PDF or screenshots of an existing product**: extract stated or visually-evident tokens the same way as Phase 2, but treat these as *rules* (must reuse) rather than *inspiration* (may reinterpret) — this is the key distinction between this phase and Phase 2.
- **Token file (JSON/CSS variables/etc.)**: parse directly; this is the highest-confidence source and should generally win conflicts over inferred tokens from images.

Output a component inventory: what exists (buttons, cards, nav patterns, form controls, data display patterns) and at what states/variants, so downstream generation knows what it can compose from versus what it would need to invent net-new.

## Phase 4 — Reconciliation & Conflict Resolution

Merge the three extractions into one token set. For every point of disagreement between sources, apply `references/conflict-resolution-heuristics.md` and produce a **Conflicts table**:

| Conflict | PRD says | Moodboard says | Design system says | Resolution applied | Needs user sign-off? |
|---|---|---|---|---|---|

Mark `Needs user sign-off? = Yes` for any conflict where the heuristics don't give a confident default (e.g. brand-identity-level decisions, not just density/spacing). Do not silently resolve those — they go into the checkpoint.

## Phase 5 — Output: The Design Brief

Produce the brief using the structure in `references/design-brief-template.md`. This is the deliverable — write it as a document the user (and a downstream skill) can consume without re-reading this conversation.

**Checkpoint (mandatory):** Present the Design Brief plus the Conflicts table and Gaps/Assumptions list. Get explicit confirmation — or resolution of the flagged conflicts — before this brief is treated as ready for downstream use. Do not proceed to screen generation in the same turn unless the user has confirmed.

## Reference files

- `references/design-brief-template.md` — the structured output format for Phase 5
- `references/conflict-resolution-heuristics.md` — default resolution order and when to defer to the user instead
