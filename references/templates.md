# Frozen templates — omni-ad

These two templates are FROZEN. They were calibrated in production (July 2026) and
verified working. Never reword, reorder, or "improve" them. The poster template has
fill-in slots marked `{LIKE_THIS}`; the video template has no slots at all — it ships
byte-identical.

## 1. Poster template (GPT Image 2.0)

### Variant A — with model (@image2)

```
Turn the product from @image1 into a highly stylized poster in {BRAND}'s style. Use @image2 as the model, keeping the face and all character details exactly the same. You can change the clothing accordingly to match {BRAND_AESTHETIC_PHRASE}. Create a premium, {CAMPAIGN_ENERGY} campaign with dramatic lighting, dynamic composition, strong contrast, {STYLE_DETAIL}, bold kinetic typography with "{PRODUCT_NAME}" as the product name and the tagline "{TAGLINE}", {BRAND_GRAPHIC_ELEMENT}, technical spec callouts along the side of the product, and make the product the hero of the poster. The ONLY text allowed on the poster is: "{PRODUCT_NAME}", "{TAGLINE}", and these three spec callouts exactly as written: "{CALLOUT_1}", "{CALLOUT_2}", "{CALLOUT_3}". Do not add any other numbers, statistics, percentages, quotes, signatures, athlete names or additional claims. Vertical 9:16 poster format, full-bleed composition designed for mobile screens
```

### Variant B — product-only (no model)

```
Turn the product from @image1 into a highly stylized poster in {BRAND}'s style, the product floating in dramatic smoke as the hero shot. Create a premium, {CAMPAIGN_ENERGY} campaign with dramatic lighting, dynamic composition, strong contrast, {STYLE_DETAIL}, bold kinetic typography with "{PRODUCT_NAME}" as the product name and the tagline "{TAGLINE}", {BRAND_GRAPHIC_ELEMENT}, technical spec callouts along the side of the product, and make the product the hero of the poster. The ONLY text allowed on the poster is: "{PRODUCT_NAME}", "{TAGLINE}", and these three spec callouts exactly as written: "{CALLOUT_1}", "{CALLOUT_2}", "{CALLOUT_3}". Do not add any other numbers, statistics, percentages, quotes, signatures, athlete names or additional claims. Vertical 9:16 poster format, full-bleed composition designed for mobile screens
```

Note: Variant B has no `{BRAND_AESTHETIC_PHRASE}` slot — in product-only posters the aesthetic is carried by `{BRAND}'s style` + `{CAMPAIGN_ENERGY}` + `{STYLE_DETAIL}`.

### Slot rules

| Slot | Rule | Example (reference build) |
|---|---|---|
| `{BRAND}` | Brand or sub-brand name | `Adidas Adizero` |
| `{BRAND_AESTHETIC_PHRASE}` | The brand's visual language + wardrobe hint, researched. Fallback if brand has no strong identity: `a premium editorial aesthetic` | `Adidas Running's bold, elite racing aesthetic — sleek marathon kit` |
| `{CAMPAIGN_ENERGY}` | 1-2 words matching product category | `high-energy sports` / `cinematic tech-lifestyle` |
| `{STYLE_DETAIL}` | One visual device fitting the product | `motion-blur speed streaks` / `subtle holographic UI accents` |
| `{PRODUCT_NAME}` | Exact official name, uppercase in callout list | `ADIZERO ADIOS PRO EVO 3` |
| `{TAGLINE}` | Official brand tagline if found; else a neutral one derived from features. NEVER a record/stat claim | `LIGHTER. FASTER. MADE TO WIN.` |
| `{BRAND_GRAPHIC_ELEMENT}` | The brand's signature mark used abstractly as a graphic. Wordmark-only brand (DJI, Sony): use `the {BRAND} wordmark as a minimal graphic element` AND add the wordmark as a 4th item in the ONLY-text list. No known mark: `a thin geometric frame as a graphic element` | `the three stripes as a graphic element` |
| `{CALLOUT_1..3}` | `"OFFICIAL TECH NAME — SHORT DESCRIPTOR"`, uppercase. Only official tech names from research; a number only if it is the brand's own headline claim | `LIGHTSTRIKE PRO EVO — ULTRALIGHT FOAM` / `ENERGYRODS — CARBON ROD SYSTEM` / `UNDER 100G — RACE DAY READY` |

## 2. Video template (Google Omni Flash)

Ships VERBATIM — no slots, no edits, byte-identical:

```
Trendy social media product ad: animate with confident fast-paced cinematic editing — clean rhythmic cuts every 1–2 seconds, each shot held just long enough to register. Smooth speed ramping, match cuts, elegant whip-pan transitions, subtle parallax layer separation, gentle handheld camera motion, bold kinetic typography animations synced to the cuts, occasional slow-motion product hero moments, soft film grain. Keep all text from the poster exactly as written. Polished, intentional pacing like a premium brand campaign — dynamic but never chaotic, no glitches, no flashing images, no strobe effects, extreme sound design restraint with crisp tactile sound effects, no music.
```

Only documented override (apply ONLY if the user explicitly asks for calmer pacing):
`cuts every 1–2 seconds` → `cuts every 2–3 seconds`, and remove `elegant whip-pan transitions, `. Any other change is forbidden.

## 3. Text-fix second pass (when GPT Image still invents text)

Don't regenerate — edit the existing poster with:

```
Keep everything identical, remove any text that is not in this list: "{PRODUCT_NAME}", "{TAGLINE}", "{CALLOUT_1}", "{CALLOUT_2}", "{CALLOUT_3}"
```

(Wordmark-brand case: append the wordmark to this list too — the list must always mirror the poster prompt's ONLY-text list exactly.)
