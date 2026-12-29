# Build Checklist (Phase 4 Self-Critique)

Run this against every screen before delivery. Answer each honestly — a screen that fails a check goes back for revision, it doesn't ship with a caveat.

## Brief fidelity

- [ ] Does this screen still read as the brief's signature direction if viewed on its own, without the brief text alongside it? (If you'd struggle to describe what makes it *this* product's design rather than a generic one, it's drifted.)
- [ ] Every color/type/spacing value traces to a `--*` custom property defined from the brief — no inline one-off values invented mid-build.
- [ ] Any place you deviated from the brief is called out explicitly in the delivery notes, with the reason — not silently changed.

## Generic-default avoidance

Check against the three clustering patterns `frontend-design` calls out as current AI-design tells — cream background + serif + terracotta accent; near-black + single acid accent; broadsheet hairline-rule layout. If the screen matches one of these **and the brief didn't specifically call for it**, treat that as a signal you defaulted instead of deriving from the brief — revise.

- [ ] Layout structure encodes something true about this content (not decorative numbering/dividers with no informational role).
- [ ] Copy is specific to this product/domain, not generic placeholder-adjacent phrasing.

## Cross-screen consistency (multi-screen builds only)

- [ ] Same token block, byte-for-byte, across all screens in this scope.
- [ ] Same component treatment for the same semantic pattern (e.g. all primary buttons look identical across screens) unless the brief specifies a deliberate variant.
- [ ] Terminology/labels match what earlier UX artifacts (personas, roles, IA) established — don't introduce a new name for something already named upstream.

## Accessibility floor

- [ ] Semantic HTML: real headings in order, landmarks (`<nav>`, `<main>`), labeled form controls.
- [ ] Visible keyboard focus states on all interactive elements.
- [ ] Text/background contrast reasonable at a glance (this is a floor check, not a substitute for `accessibility-review`'s full WCAG pass).
- [ ] Responsive down to a mobile viewport without broken layout.

## States coverage

- [ ] Every state identified in Phase 2 (empty/loading/error/populated/restricted) is actually present in the delivered output, not just the happy-path populated state.

If any box is unchecked and can't be justified as an explicit, brief-consistent decision, fix it before delivery rather than noting it as a known issue.
