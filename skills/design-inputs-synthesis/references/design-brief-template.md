# Design Brief Template

Fill this out fully in Phase 5 of `design-inputs-synthesis`. This is the artifact downstream generation skills (e.g. `prd-to-hifi-html`) consume — write it to stand alone, without requiring the reader to have seen the source conversation.

---

## 1. Sources Used

State plainly which of the three input types were actually provided and used. Example:

- PRD/BRD: ✅ (or reused from `ux-design-os` Phase 1 — note which)
- Moodboard: ✅ (N images / references)
- Design system: ❌ not provided — moodboard is primary visual authority

## 2. Product Context (from PRD)

- Product type & primary user goal
- Roles/personas involved
- Platform & accessibility constraints
- Brand/tone language as stated in the PRD

## 3. Design Tokens

### Color
| Role | Value | Source |
|---|---|---|
| Primary / accent | | |
| Background | | |
| Surface / card | | |
| Text (primary/secondary) | | |
| Semantic (success/warning/error) | | |

### Typography
| Role | Character | Source |
|---|---|---|
| Display | | |
| Body | | |
| Utility/caption | | |

### Layout
- Density (airy / balanced / dense):
- Grid/spacing rhythm:
- Card/border/elevation treatment:

### Motion (if applicable)
- Character (snappy/subtle/showy/none specified):

### Signature Element(s)
- The 1–2 things this design should be recognizable by, and why they fit the product context (not just "because the moodboard had it").

## 4. Component Inventory (from design system, if provided)

| Component | Available? | Variant/state coverage | Notes |
|---|---|---|---|

Mark anything the PRD will need that isn't covered as **net-new — needs design decision downstream**.

## 5. Conflicts Table

(Copy from Phase 4 output — do not summarize away disagreements.)

| Conflict | PRD says | Moodboard says | Design system says | Resolution applied | Needs user sign-off? |
|---|---|---|---|---|---|

## 6. Gaps & Assumptions

Anything not covered by any input, and what was assumed to fill it. Flag confidence (safe default vs. genuine guess).

## 7. Open Questions for User Sign-Off

Pull every `Needs user sign-off? = Yes` row here as a direct question, so this section alone can drive the checkpoint conversation.
