# Conflict Resolution Heuristics

Used in Phase 4 of `design-inputs-synthesis` to decide, by default, which source wins when the PRD, moodboard, and design system disagree — and when to stop applying a default and defer to the user instead.

## Default resolution order (most to least authoritative)

1. **PRD/BRD functional constraints** — anything stated as a requirement (accessibility level, platform, must-support-existing-users) is non-negotiable. Neither the moodboard nor the design system can override a functional constraint; if one conflicts with a stated requirement, the requirement wins and the other input is flagged as unusable as-is.
2. **Design system tokens/components** — where a design system reference exists, treat its literal tokens (exact hex values, exact type scale, exact spacing units) as the ground truth for *implementation*. This is what makes the output buildable and consistent with existing product surfaces, not just good-looking.
3. **Moodboard direction** — governs *character*: mood, density, signature elements, tone of imagery/illustration, layout rhythm. It should shape how the design-system tokens are composed and which optional patterns get emphasized, not override the literal token values.
4. **PRD tone/brand language** — lowest-priority tiebreaker only used when moodboard and design system are both silent on a question (e.g. neither says anything about motion, but the PRD says "playful").

## Worked examples

- **Moodboard uses a warm terracotta accent; design system's accent token is blue.** → Design system wins on the literal color. Note the moodboard's warmth as a direction that can still show up in imagery, illustration style, or copy tone, not in the primary accent hex.
- **Moodboard is dense/utilitarian; PRD describes a "delightful onboarding experience" for first-time consumer users.** → This is a real conflict, not a spacing nitpick — it affects whether the whole direction is airy/marketing-style or dense/utility-style. Flag for user sign-off; do not default.
- **Design system has no component for a pattern the PRD requires (e.g. a multi-step wizard).** → Not a conflict between sources, but a gap. Note it as "no library coverage — compose from primitives or flag as net-new component," matching the `compose-from-primitives` / `blocked` vocabulary used in `apply-design-system`, so downstream skills stay consistent.
- **Moodboard images are all high-polish marketing sites; PRD describes an internal admin tool for ops staff.** → Functional/context mismatch. Resolve by extracting only the *transferable* qualities (type character, color mood, signature motif) and explicitly downgrading density/whitespace/imagery-heaviness expectations to match the internal-tool context. State this downgrade in the brief rather than applying moodboard density directly.

## When to defer to the user instead of applying a default

- The conflict is about **brand identity**, not implementation detail (e.g. which of two very different visual personalities the product should have).
- Resolving it one way forecloses a decision that's expensive to reverse later (e.g. picking a layout paradigm — dashboard-grid vs. narrative-scroll — before any screens exist).
- The design system reference is **incomplete or ambiguous** enough that "compliance" can't actually be verified (e.g. only a few components shown, unclear if it's exhaustive).
- Two inputs conflict at roughly equal authority and the heuristics above don't cleanly separate them (e.g. PRD tone language directly contradicts an explicit design-system component choice).

In all deferred cases: present the conflict plainly, state what applying each option would mean concretely, and recommend one option with rationale — but let the user make the call, per the "design partner, not autopilot" principle.
