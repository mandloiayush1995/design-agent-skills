---
name: wireframe-intent-extraction
description: Parses PRD/BRD text, wireframe images, and moodboard/inspiration screenshots into a single structured layout+component specification (JSON) plus a human-readable summary, ready to feed a hifi generation stage. Use whenever the user provides a PRD, a lowfi wireframe, or moodboard/inspiration images and wants to move toward a hifi design or prototype — even if they don't explicitly say "extract" or "parse." Also use when the user wants to check whether their PRD/wireframe/moodboard inputs conflict with each other before generation starts.
---

# Wireframe Intent Extraction

Converts messy, multi-format design inputs (requirements doc + reference images) into one unambiguous, traceable spec that a generation stage (e.g. `frontend-design`) can build from without guessing.

## Why this exists (don't skip this reasoning)

Generation quality is capped by input quality. If layout, components, states, and visual tone are left implicit across three different documents, the generation stage will silently invent the gaps — and "the AI made something up" is the single most common failure mode in this pipeline. This skill's job is to make every downstream design decision traceable to a source, and to surface conflicts BEFORE generation, not after.

## Inputs this skill handles

Any subset of:
1. **PRD/BRD text** — primary source for information architecture, component inventory, states/edge cases, business constraints
2. **Wireframe image(s)** — primary source for layout/structure/hierarchy (spatial ground truth)
3. **Moodboard/inspiration screenshots** — primary source for visual tone: color impressions, density, typography style, brand feel

Not all three are always present. Degrade gracefully:
- No wireframe image → derive layout regions from PRD's IA section, flag as `"source": "inferred_from_prd"` (lower confidence than spatial ground truth)
- No moodboard → leave `style_signals` sparse, flag as `open_question`, don't invent a visual direction
- No PRD → extract what you can from images alone, but component *behavior* and *states* usually can't be seen in a static image — flag heavily

## Workflow

### Step 1 — Inventory what's actually present
List which of the three input types you have. State this explicitly before proceeding — don't silently assume an input exists.

### Step 2 — Parse PRD (if present)
Extract into structured form:
- Layout regions / IA (from sections like "Information Architecture")
- Component inventory (explicit component lists)
- States & edge cases (empty, loading, error, warning/risk states — these MUST propagate to the component spec, not get dropped)
- Visual/brand direction (tone descriptors, density preference)
- Explicit out-of-scope items (do not generate these even if visually tempting)

### Step 3 — Analyze wireframe image(s) (if present)
View each image. Extract:
- Layout regions in reading order (top to bottom, left to right) with approximate relative sizing (hero/primary vs. secondary)
- Component types per region (chart, table, card, list, nav, etc.) — describe structurally, don't guess exact styling
- Hierarchy signals (what's largest/first vs. smallest/last)

### Step 4 — Analyze moodboard/inspiration image(s) (if present)
View each image. Extract only what's visually evident — do not invent brand meaning:
- Color palette impression (dominant hues, not exact hex unless a swatch is clearly shown)
- Typography impression (serif/sans, weight, size contrast)
- Density (spacious vs. dense)
- Overall tone descriptors (e.g., "clinical/trustworthy" vs. "playful")

### Step 5 — Merge and reconcile
Combine into the unified schema (below). For every field, tag `"source"` with exactly where it came from: `"prd:section_4.3"`, `"wireframe_image:1"`, `"moodboard_image:2"`, or `"inferred"`.

**Actively check for conflicts** between sources (e.g., PRD says "information-dense power-user tool," moodboard shows a spacious minimal layout). Do not silently pick one — populate the `conflicts` array and surface it to the user before generation proceeds.

### Step 6 — Output both formats
1. The JSON spec (machine-readable, for the generation stage)
2. A short human-readable summary (component count, region count, conflicts found, open questions) — this is what the user actually reads to sanity-check before generation runs

## Output JSON Schema

```json
{
  "meta": {
    "inputs_provided": ["prd", "wireframe_image", "moodboard_image"],
    "confidence": "high | medium | low"
  },
  "layout_regions": [
    {
      "id": "string",
      "name": "string",
      "priority": "hero | primary | secondary | tertiary",
      "description": "string",
      "source": "string"
    }
  ],
  "components": [
    {
      "id": "string",
      "type": "string (e.g. stat_display, line_chart, data_table, status_chip, card, empty_state)",
      "region_id": "string",
      "props": { "...": "..." },
      "states": ["default", "loading", "empty", "error", "warning"],
      "responsive_behaviors": ["e.g. truncate_with_tooltip, stack_to_card_below_768px"],
      "source": "string"
    }
  ],
  "style_signals": {
    "palette_impression": "string",
    "typography_impression": "string",
    "density": "spacious | balanced | dense",
    "tone": "string",
    "source": "string"
  },
  "conflicts": [
    { "description": "string", "sources_in_conflict": ["string"], "recommendation": "string" }
  ],
  "open_questions": ["string"]
}
```

## Test Assertions (run these against every output)

1. **Traceability coverage** — every object in `layout_regions` and `components` has a non-empty `source` field. Fail if any component has no traceable origin (this catches silent invention).
2. **State coverage** — every edge case named in the PRD's states section appears in either a component's `states` array (data/lifecycle states: empty, loading, warning, error) or its `responsive_behaviors` array (layout behaviors: truncation, breakpoint reflow). Fail if a PRD-documented edge case is missing from both.
3. **Conflict detection** — if both a PRD visual-direction statement and a moodboard/wireframe are provided, and they imply different density/tone, `conflicts` must be non-empty. Fail if a conflict is visually/textually obvious but the array is empty (this catches false confidence).

## Notes

- This skill produces the *spec*, not the design. Resist the urge to make aesthetic decisions here (exact colors, exact copy) — that belongs to the generation stage. This skill's only job is: what exists, where, in what state, traceable to what source, and where sources disagree.
- If `open_questions` or `conflicts` is non-empty, generation should not proceed silently — the user should see and resolve them first.
