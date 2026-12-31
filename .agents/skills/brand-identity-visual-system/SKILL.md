---
name: brand-identity-visual-system
description: Builds a practical brand identity system - logo rules, color palette with tokens and accessibility, type scale, grid/spacing, icon/illustration style, motion signature, imagery direction and a one-page brand guide. Use for new brands or design-system audits.
---

# Brand Identity Visual System

An identity is **a small set of decisions applied consistently**. You need: a logo with rules, 2 palettes (hex tokens), a type system, spacing/grid, one imagery direction, one motion signature - documented on one page so anyone can apply it.

## 1. Logo System

- Primary lockup (horizontal), stacked variant, icon/monogram, wordmark only - max 4 files (SVG).
- Clear space = height of the mark's counter or the "x" of the wordmark (min 0.5x); minimum size: icon 16 px (favicon), wordmark 120 px wide on screen.
- Approved backgrounds: dark, light, accent (3 logo color variants); define contrast rules (never on busy photos without a scrim).
- Don'ts: stretch, rotate, recolor outside the palette, add shadows/glows, outline, place on conflicting colors.

## 2. Color System

```css
:root {
  /* primitives */
  --ink-900: #0B0B0D; --ink-700: #1A1A1F; --ink-500: #3A3A42;
  --paper-50: #F4F1EA; --paper-100: #EAE5D9;
  --gold-500: #E5B94C; --gold-600: #C8A24A; --gold-700: #9A7A33;
  --red-500: #E03B2F; --green-600: #2E9E6B;
  /* semantic */
  --color-bg: var(--ink-900); --color-surface: var(--ink-700);
  --color-text: var(--paper-50); --color-muted: #A9A29A;
  --color-accent: var(--gold-500); --color-on-accent: var(--ink-900);
  --color-line: rgba(255,255,255,.10);
}
```
- 60/30/10 rule: 60% neutral background, 30% secondary neutral, 10% accent (plus semantic colors for states).
- Provide hex values in the guide (for video/graphic tools) + CSS tokens (for web) - identical.
- Contrast check: text on bg >= 4.5:1; accent on bg >= 3:1 for large text/UI; on-accent text >= 4.5:1.

## 3. Typography

| Role | Family | Weight | Size (web) | Tracking |
| --- | --- | --- | --- | --- |
| Display | Cormorant Garamond / Instrument Serif | 500-600 | clamp(3rem, 6vw, 5.5rem) | -0.02em |
| Heading | same as display or grotesque | 600 | clamp(1.6rem, 2.5vw, 2.25rem) | -0.01em |
| Body | Inter / Vazirmatn | 400 | 16-18 px | 0 |
| Label | Inter | 500-600 | 12-13 px uppercase | +0.12em |
| Data | JetBrains Mono | 500 | 14-16 px tabular | 0 |

- Max 2 families + 1 mono; max 3 weights per family.
- Persian pairing: Vazirmatn (body/display) + Inter for Latin; ensure mixed-language line rules (separate lines, no letter-spacing on Persian).
- Fallback stacks specified; fonts licensed for web + video use (check the license for broadcast/commercial).

## 4. Grid, Spacing, Radii, Elevation

- Spacing scale: 4/8 base (4, 8, 12, 16, 24, 32, 48, 64, 96, 128).
- Grid: 12-column desktop, 4-column mobile; gutters 24-32 px; page margin 5-8vw.
- Radii: none / 8 (controls) / 16-24 (cards) / pill (tags, buttons if brand is friendly).
- Elevation: 3 shadows max (sm: 0 2px 8px; md: 0 12px 32px; lg: 0 30px 80px), always neutral black.
- Iconography: one family (stroke 1.5-2 px, rounded or sharp per brand), 24 px grid.

## 5. Imagery & Art Direction

- Photography: subject, lighting, lens, color treatment (1-line brief + 4 reference images).
- Color grading direction: e.g. "obsidian + warm highlights, low saturation, grain 4%".
- Illustration/AI: line art density, palette (2 colors + accent), texture (grain 5%), avoid purple-gradient AI look.
- Do/don't board: 4 good references + 4 anti-references.

## 6. Motion Signature

- Two curves: `--ease-out: cubic-bezier(.16,1,.3,1)` and `--ease-in-out: cubic-bezier(.65,0,.35,1)`.
- Durations: micro 100-180 ms, UI 200-350 ms, scene 500-800 ms.
- One brand gesture: e.g. "elements rise 16 px and settle" or "a gold hairline draws in".
- Logo sting: 1.5-2.5 s, one mechanic (see `ae-logo-reveal-animations`).
- Banned: bounce/elastic everywhere, glitch for a luxury brand, rainbow gradients.

## 7. Voice (one paragraph + 5 rules)

- Tone: 3 adjectives (e.g. "calm, precise, confident"); 2 "we say / we never say" examples.
- Sentence length, formality (تو vs شما in Persian - pick ONE), emoji policy, punctuation.

## 8. Brand Guide Deliverable (one-page + tokens)

1. Title + version/date.
2. Logo: files list, clear space, min size, variants, don'ts.
3. Colors: swatches with hex/role + contrast notes.
4. Typography: families, scale, pairing, Persian rules.
5. Spacing/grid/radii/elevation.
6. Imagery + motion references.
7. Voice rules + 2 sample sentences.
8. CSS tokens block (`:root`) copy-pasteable.

Also deliver: `tokens.css`, `logo/` SVGs, README in the repo, and 3 sample templates (social post, thumbnail, slide) to show the system applied.

## 9. Anti-Patterns

- 12 colors with no semantic roles; accent used as background.
- 4 font families and 6 weights.
- Logo used on a photo without a scrim.
- A brand guide that lists hex codes but no contrast/token guidance (impossible to apply consistently).
- Mixing Persian formality (تو / شما) across pages.
- Copying a trendy palette without checking contrast on the actual product.
- No fallback fonts, no license check for commercial/broadcast use.
- Motion rules that ignore reduced-motion on web.

## 10. QA Checklist

1. Logo: 4 SVG files, clear space + min size + background variants + don'ts.
2. Palette: primitives -> semantic tokens; hex list for video tools; contrast verified (4.5:1 text, 3:1 UI).
3. Type: 2 families + 1 mono; scale roles; Persian pairing rules; licenses confirmed for web+video.
4. Spacing scale + grid + 3 radii + 3 shadows defined.
5. Imagery: 4 do + 4 don't references; one-line lighting/grade direction.
6. Motion: 2 curves, 3 durations, 1 signature gesture, logo sting spec.
7. Voice: 3 adjectives, تو/شما decided, say/never-say examples.
8. Deliverables: one-page guide, tokens.css, logo folder, 3 applied templates.
9. All assets exported (SVG logos, woff2 fonts, PNG swatches) and versioned.
10. A new contributor can apply the system from the one-pager without asking.
