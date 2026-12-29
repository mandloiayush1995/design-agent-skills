---
name: moodboard-analysis
description: Extract a concrete visual language (color palette, typography mood, spacing density, imagery/iconography style, tone) from moodboard images into a design-tokens draft. Use this whenever the user shares moodboard/inspiration images alongside a PRD-driven prototyping task, or says "here's my moodboard," "match this style," "extract the visual direction from these references." Always run this BEFORE html-prototype-generator when moodboard images are part of the input — do not let visual direction stay implicit in the model's memory of the images; it must be written down as explicit tokens first, since detail degrades by the time HTML is generated several turns later.
---

# Moodboard Analysis

## Purpose

Moodboards communicate feeling, not specification. This skill's job is to force that feeling into **explicit, reusable tokens** before any code gets written. Skipping this step is the most common cause of prototypes that "don't quite match the vibe" — the visual intent existed only as a vague impression, not as data.

## Input

One or more moodboard images (uploaded or fetched). Optionally, `requirements.json` for context on product tone (e.g., a fintech dashboard moodboard should not be interpreted as playful just because a reference image has bright colors — cross-check against the product's stated audience/tone).

## Process

1. **Look at every image individually first**, then synthesize — don't average impressions across images without examining each.
2. **Extract, don't interpret loosely.** For color, name approximate hex values, not just "blue-ish." For type, describe measurable characteristics (serif/sans, weight range, x-height, letter-spacing tendency) not just adjectives like "modern."
3. **Note what's absent, not just present.** If every reference avoids drop shadows, that's a token decision (flat design) as real as any color choice.
4. **Separate consistent signals from outliers.** If 4 of 5 images share a palette family and one doesn't, flag the outlier rather than averaging it in and diluting the direction.
5. **Capture density/spacing**, which people often forget: are references airy/generous or dense/information-heavy? This materially affects prototype layout later.

## Output schema (`moodboard_tokens.json`)

```json
{
  "color": {
    "primary": "#hex",
    "secondary": "#hex",
    "accent": "#hex",
    "neutral_range": ["#hex", "#hex"],
    "notes": "warm/cool bias, saturation level, any consistent color role pattern"
  },
  "typography": {
    "heading_style": "serif|sans|display, weight tendency, size contrast level",
    "body_style": "",
    "notes": ""
  },
  "spacing_density": "airy | balanced | dense",
  "imagery_style": "photography|illustration|3D|abstract, treatment notes",
  "iconography_style": "",
  "surface_treatment": "flat | subtle depth | heavy shadow/skeuomorphic",
  "tone_keywords": ["3-5 words max, grounded in what was actually observed"],
  "outliers_excluded": ["images/elements that didn't fit the dominant direction, and why"]
}
```

## Guardrails

- Never output tone_keywords that aren't traceable to something visually observed — no generic marketing adjectives ("innovative," "bold") without a visual basis cited.
- If moodboard images conflict with the product's audience/context from `requirements.json` (e.g., playful moodboard for a compliance-heavy B2B tool), surface that tension explicitly rather than silently picking one.
- Don't extract more than 2-3 accent colors — moodboards often contain visual noise that isn't meant to become a system color.

## Handoff

Output feeds `design-tokens-reconciler` next, which will merge this with any existing documented design system (if one exists) rather than treating moodboard tokens as automatically final.
