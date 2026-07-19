# omni-ad

A [Claude Code](https://claude.com/claude-code) skill that turns any product into a complete AI ad — with prompts your image model can't hallucinate fake specs into.

You give it a product name (+ a product photo when you generate). It researches the product's real standout features on the web, then hands you two ready-to-paste prompts:

1. **Poster prompt** (GPT Image 2.0) — a stylized 9:16 campaign poster where every word on the poster is locked to an "ONLY text allowed" list built from sourced, official claims. No invented "145G" weights, no fake "+6.5%" stats, no fabricated athlete signatures.
2. **Video prompt** (Google Omni Flash) — a frozen, calibrated editing prompt that animates the poster into a full ad. Fast-paced but never chaotic. The poster carries all the branding, so this prompt never changes per product.

## How it works

```
you: /omni-ad WHOOP 5.0
      ↓
skill asks: with model or product-only?
      ↓
skill researches the product (official tech names, headline claims, tagline)
      ↓
you get: poster prompt + video prompt + sources, saved to a .md file
      ↓
generate poster (GPT Image 2.0, 9:16) → use it as Start frame (Google Omni Flash) → done
```

Example spec callouts it produced for real products — all sourced, zero invented:

- `HEALTHSPAN — WHOOP AGE & PACE OF AGING` · `HEART SCREENER — FDA-CLEARED ECG` · `14+ DAY BATTERY — ALWAYS ON` (WHOOP 5.0)
- `LIGHTSTRIKE PRO EVO — ULTRALIGHT FOAM` · `ENERGYRODS — CARBON ROD SYSTEM` · `UNDER 100G — RACE DAY READY` (Adidas Adizero Adios Pro Evo 3)

## Install

```bash
git clone https://github.com/aipauloshimas/omni-ad ~/.claude/skills/omni-ad
```

Windows (PowerShell):

```powershell
git clone https://github.com/aipauloshimas/omni-ad "$env:USERPROFILE\.claude\skills\omni-ad"
```

That's it. Open Claude Code and run `/omni-ad <product name>`.

## Prerequisites

- **Claude Code** with web search available (used to research real product specs).
- Access to **GPT Image 2.0** (poster) and **Google Omni Flash** (video) on whatever generation platform you use — the skill only writes the prompts; you paste them wherever those models run.

No scripts, no dependencies, no API keys — the skill is two markdown files.

## Usage

```
/omni-ad DJI Osmo Pocket 3
```

- Choose **with model** (attach a multi-angle face sheet as `@image2` to lock identity) or **product-only** (floating hero shot).
- Attach a clean product photo as `@image1` when you generate the poster.
- Generate the poster at 9:16, then drop it as the **Start frame** in Google Omni Flash with the video prompt (End frame empty). The ad inherits every bit of branding from the poster.
- If the image model still sneaks extra text in, the skill includes a one-line "text-fix" edit pass — no regeneration needed.

## Why the text lock matters

Image models love inventing plausible-looking specs: weights, percentages, fake quotes with signatures. This skill's core rule is that **the model never decides factual text** — the prompt enumerates the only strings allowed on the poster, and every one of them comes from the brand's own published claims (with sources cited back to you).

## Credits

Workflow inspired by a reel from Simone Ferretti ([@sferro21](https://www.instagram.com/sferro21/)). The original was a manual prompt walkthrough — this repo rebuilds it as a Claude Code skill with recalibrated video pacing (fast, not frantic) and the anti-hallucination text-lock system.

## License

[MIT](LICENSE)
