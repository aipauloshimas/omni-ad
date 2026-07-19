---
name: omni-ad
description: Use when the user provides a product image and/or product name and wants the poster + video ad prompt pair (the stylized-poster-to-animated-ad workflow using GPT Image 2.0 and Google Omni Flash). Triggers include "omni ad", "make an ad for this product", "product ad prompt", "poster ad", "ad prompt for [product]", or continuing a session where a product was chosen for this ad format. Recognized in any language.
---

# omni-ad: product → poster prompt + video prompt

Turn a product (image + name) into two ready-to-paste prompts: a stylized 9:16 poster (GPT Image 2.0) and an animated ad (Google Omni Flash) that inherits all branding from that poster.

**Core principle: image models must never decide factual text.** Every word on the poster is dictated verbatim in an "ONLY text allowed" list, sourced from real research. The video prompt is a frozen template — the poster carries all branding, so the video prompt never changes per product.

**REQUIRED:** Read `references/templates.md` (same folder) before filling anything. Templates are frozen; only fill the marked slots.

## Workflow

### 1. Inputs (one question max)

Need: product name + product image (`@image1`). If not stated, ask ONE combined question: with model (`@image2` = multi-angle face sheet, locks identity) or product-only (floating hero shot)? Accept an optional style/brand override (e.g. "more editorial aesthetic"). (The research-failure ask in step 2 is a separate, allowed stop — "one question" applies to this setup step only.)

### 2. Research the product (WebSearch)

Find the 3 standout features. Hard rules:

- Callouts use the brand's OFFICIAL technology names (`"ENERGYRODS — CARBON ROD SYSTEM"`), uppercase, format `"NAME — SHORT DESCRIPTOR"`.
- A number appears ONLY if it is the brand's own headline claim found in a source (`UNDER 100G`). Never compute, estimate, or round one yourself.
- Tagline: official if found; otherwise write a neutral one from the features. Never a record/stat claim.
- Also research the brand's visual language (fills `{BRAND_GRAPHIC_ELEMENT}`, and `{BRAND_AESTHETIC_PHRASE}` in Variant A).
- Niche product, nothing reliable found → ASK the user, in one bundled message: the 3 features (format `"NAME — SHORT DESCRIPTOR"`), plus optionally official tagline and brand aesthetic/signature mark (fallbacks exist for those). Never guess features.
- Keep the source URLs; they ship with the delivery.

### 3. Fill the poster template

Use Variant A (model) or B (product-only) from `references/templates.md`, filling every `{SLOT}` per the slot-rules table. The "ONLY text allowed" list must contain exactly: product name, tagline, 3 callouts — nothing else.

### 4. Video prompt

Copy the frozen video template byte-identical. No adaptation to the product — ever. Only the documented pacing override exists, and only on explicit user request.

### 5. Deliver

1. Chat: both prompts in copyable blocks + setup line (in your generation platform: GPT Image 2.0, references attached, 9:16 → generate poster; then Google Omni Flash, poster as Start frame, End frame empty) + sources.
2. Save `omni-ad - {product}.md` in the session folder: prompts, features, sources, setup, and the text-fix second pass from templates.md.

## Final checklist (verify before delivering)

- [ ] Video prompt byte-identical to template (diff it mentally — no product words leaked in)
- [ ] ONLY-text list = name + tagline + exactly 3 callouts (+ brand wordmark only in the wordmark-brand case, templates.md)
- [ ] Zero numbers outside sourced brand claims
- [ ] 9:16 clause present in poster prompt
- [ ] Sources listed; file saved

## Red flags — STOP and fix

- "I'll add this spec, it's probably right" → invented stat (the failure this skill exists to prevent: a generated poster shipped "145G" and "6.5% more energy return", both fake)
- "The video prompt would work better with [product term]" → template violation; branding comes from the poster
- "Research found nothing but I can infer the features" → ask the user instead
- Rewording a template "for clarity" → frozen means frozen

## Common mistakes

| Mistake | Fix |
|---|---|
| Poster generated with extra invented text | Run the text-fix second pass (templates.md §3), don't regenerate |
| Ad too frantic | It used an uncalibrated prompt; the frozen template already fixes pacing |
| Model's face drifts | `@image2` must be a multi-angle sheet, not a single photo |
| Video in wrong aspect | Omni Flash inherits the start frame — the 9:16 clause in the poster prompt is what guarantees it |
