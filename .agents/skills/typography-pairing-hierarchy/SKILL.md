---
name: typography-pairing-hierarchy
description: Builds typographic systems for web and UI - font pairing rules, modular type scales, hierarchy by size/weight/color/spacing, measure and leading, variable fonts, and Persian/Latin bilingual typesetting. Use when a page "feels off" or when setting up a design system.
---

# Typography Pairing & Hierarchy

Typography is **hierarchy + system**. Pick 2 families max, a scale of 6-8 sizes, and decide hierarchy through size/weight/color/spacing - not by making everything bold and big.

## 1. Pairing Rules

| Pairing pattern | Example | Why it works |
| --- | --- | --- |
| Serif display + neutral grotesque | Cormorant Garamond + Inter | contrast of voice vs function |
| Grotesque display + humanist body | Space Grotesk + Source Sans 3 | shared geometry, different warmth |
| Condensed display + mono details | Bebas Neue + JetBrains Mono | editorial/technical contrast |
| One superfamily, 2 optical sizes | Inter Display + Inter Text | guaranteed harmony |
| Mono as accent only | Geist Mono for labels/numbers | one voice for data |

Compatibility test: same x-height ratio (±10%), similar stroke contrast, not two personalities fighting (e.g., a blackletter + a rounded tech font). When in doubt: **one family, two weights, a scale**.

Persian + Latin:
| Persian | Latin companion | Notes |
| --- | --- | --- |
| Vazirmatn | Inter / Manrope | same neutral tone; great default |
| Estedad | Geist / Inter | modern UI |
| IRANSansX | Roboto / Inter | legacy, wide |
| Sahel | IBM Plex Sans | slightly rounder |
- Persian at the same px looks smaller: `font-size: 1.06-1.12em` relative to Latin; line-height 1.6-1.8 (Persian needs taller lines for dots/diacritics).

## 2. Type Scale (1.2-1.333 ratio, fluid)

```css
:root {
  --step--1: clamp(.875rem, .84rem + .2vw, .95rem);
  --step-0:  clamp(1rem, .96rem + .25vw, 1.125rem);
  --step-1:  clamp(1.2rem, 1.1rem + .5vw, 1.4rem);
  --step-2:  clamp(1.44rem, 1.3rem + .7vw, 1.75rem);
  --step-3:  clamp(1.73rem, 1.5rem + 1.1vw, 2.25rem);
  --step-4:  clamp(2.07rem, 1.7rem + 1.8vw, 3rem);
  --step-5:  clamp(2.49rem, 1.9rem + 3vw, 4rem);
  --step-6:  clamp(2.99rem, 2rem + 4.5vw, 5.25rem);
}
```
- Use 6-8 steps; assign each step a role (body, lead, h3, h2, h1, display).
- Body 16-18 px; never below 14 px for primary text.

## 3. Hierarchy Toolkit (in order of power)

1. **Size** (2x+ difference between adjacent levels).
2. **Weight** (only 2 weights usually: 400/500 body, 600/700 headings; avoid 800+ everywhere).
3. **Color/opacity** (headings 100%, body 70-80%, meta 50-60%).
4. **Space** (margin-top before a heading 2x the paragraph spacing - whitespace is hierarchy).
5. **Case/tracking** (uppercase + letter-spacing for eyebrows, not for headlines).
6. **Decoration** (underline/italic accent - last resort).

Hierarchy fails when 3 levels look similar (h2 28px/600 vs h3 24px/600 is a weak step -> use 36 vs 22).

## 4. Measure, Leading, Tracking

| Text | Measure | Line-height | Tracking |
| --- | --- | --- | --- |
| Body | 45-75 chars (55-65 ideal) | 1.5-1.65 | 0 to +0.01em |
| Lead / subhead | 40-60 chars | 1.35-1.5 | -0.005em |
| H1/H2 | n/a (2-3 lines max) | 0.95-1.1 | -0.02 to -0.04em |
| Eyebrow/label | short | 1.2 | +0.08 to +0.16em |
| Mono/code | 60-80 chars | 1.5 | 0 |
| Persian body | 45-65 chars | 1.65-1.85 | 0 (no letter-spacing!) |

**Never letter-space Persian/Arabic** (it breaks joined letters). Latin all-caps only.

## 5. Micro-typography Checklist

- Curly quotes “ ” and ’ in prose; en dash for ranges (2020–2024), em dash sparingly.
- `text-wrap: balance` on headings (short) and `text-wrap: pretty` on body (Chrome).
- `hanging-punctuation: first` where supported (quotes at line start).
- `font-variant-numeric: tabular-nums` for tables/prices/counters.
- `font-feature-settings: "ss01"` only if the font's alternate glyphs are intentional.
- `hyphens: manual` or `auto` with `lang` set (never hyphenate Persian).
- `text-underline-offset: 0.15em; text-decoration-thickness: 1px` for links.
- `::selection` color matching the accent.
- `-webkit-font-smoothing: antialiased` only on macOS dark text; test.

## 6. Loading and Performance

- Self-host woff2; `font-display: swap` + `size-adjust`/`ascent-override` fallback metrics to avoid CLS.
- Subset to the characters used (Latin basic + Persian Arabic block for Persian).
- Preload only the primary heading font (1-2 files); `crossorigin`.
- Variable fonts: one file for 400-700 weights (saves requests); watch file size (< 150 KB subset).
- Use `font-stretch`/`font-optical-sizing: auto` for display vs text optical sizes.

## 7. Anti-Patterns

- 3+ families, 5 weights, 11 sizes.
- Everything centered with the same weight.
- Letter-spacing on Persian/Arabic.
- Body text under 14 px or over 80 characters per line.
- Uppercase long headlines (hard to read).
- Pure black `#000` text on pure white (halation) - use `#111`/`#1A1A1A`; off-white `#FAF8F4` background.
- Fake bold/italic (`font-synthesis`) instead of real weights.
- Line-height 1.0 on body; 1.6 on a 96 px display headline.

## 8. QA Checklist

1. Max 2 families (+ mono accent); max 3 weights used.
2. Scale: <= 8 steps, each mapped to a semantic role.
3. Adjacent heading levels differ by >= 1.4x in size (or clear weight/color difference).
4. Body measure 45-75ch (Persian 45-65), line-height 1.5-1.65 (Persian 1.65-1.85).
5. No letter-spacing on Persian; all-caps only for short labels.
6. Headings use `text-wrap: balance`; no orphan words.
7. Numbers in tables use tabular-nums; quotes are curly.
8. Fonts self-hosted woff2, subset, `font-display: swap`, no CLS (fallback metrics).
9. Contrast: body >= 4.5:1; headings >= 3:1 (large); check muted text over its background.
10. 390 px mobile: h1 >= 2rem, body >= 16 px, no horizontal overflow from long Latin words (`overflow-wrap: anywhere` where needed).
