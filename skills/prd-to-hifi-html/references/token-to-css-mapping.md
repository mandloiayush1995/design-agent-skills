# Token-to-CSS Mapping

How to translate a `design-inputs-synthesis` Design Brief into implementation, and how to keep multiple screens consistent.

## Shared token layer

Define one block of CSS custom properties per build (shared across all screens in the scope), derived directly from the brief's Section 3 (Design Tokens). Naming convention:

```css
:root {
  /* Color — role-based naming, not hex-based naming */
  --color-primary: #____;
  --color-bg: #____;
  --color-surface: #____;
  --color-text-primary: #____;
  --color-text-secondary: #____;
  --color-success: #____;
  --color-warning: #____;
  --color-error: #____;

  /* Typography */
  --font-display: ____;
  --font-body: ____;
  --font-utility: ____;

  /* Spacing scale — derive the actual scale from the brief's layout density note,
     don't default to a generic 4px/8px scale unless the brief supports it */
  --space-1: ____;
  --space-2: ____;
  --space-3: ____;
  --space-4: ____;

  /* Radius / elevation — from brief's card/border treatment */
  --radius: ____;
  --shadow-card: ____;

  /* Motion — only if the brief specifies a character; omit rather than invent */
  --ease-standard: ____;
  --duration-standard: ____;
}
```

For multi-screen builds: define this block once, paste identically into every screen's `<style>` block (since each HTML file must stay self-contained), and treat any screen that redefines a value differently as a consistency defect to fix, not a stylistic choice.

## Why role-based, not value-based, naming

`--color-primary` rather than `--color-terracotta`: if a brief token changes after a fidelity-check revision, you update one variable's *value*, not every screen's markup. This is also what makes the connection back to the brief auditable — a reviewer can check "does `--color-primary` match Section 3 row 1 of the brief" without reading the whole stylesheet.

## Component sourcing in code

Match the Phase 2 sourcing classification to how you build the section:

- `exact-reuse`: if the design system reference included actual markup/CSS specs (not just a Figma component), replicate its structure directly rather than approximating from a screenshot.
- `composed`: build from the same token layer as a combination of smaller patterns (e.g. a "metric card" composed from the card treatment + typography scale + color roles already defined) — don't introduce one-off values for a composed section.
- `net-new`: build using the token layer so it's visually consistent, but call this out clearly in the delivery notes as a section with no design-system precedent — it's a candidate for the design system to formally adopt later, not a settled pattern.

## Motion

Only implement motion the brief actually specifies a character for (Section 3's Motion row). If the brief is silent, prefer no motion or minimal, functional transitions (hover/focus states) over inventing a motion language — an unbriefed animation choice is exactly the kind of drift the brief-driven approach exists to prevent.
