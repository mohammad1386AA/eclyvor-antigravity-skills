---
name: dark-luxury-landing-pages
description: Builds dark, luxury landing pages with an obsidian-gold system - palette tokens, glass panels, serif+grotesque pairing, hairline borders, restrained motion, section rhythm and mobile polish. Use for premium services, agencies, product launches and portfolio sites.
---
> **Global Taste Rule:** Always enforce root [AGENTS.md](../../../AGENTS.md) — anti-AI-slop, asymmetric human pacing, organic texture, zero template clichés.

# Dark Luxury Landing Pages

Dark luxury = **depth, restraint, and light discipline**. Obsidian background, one warm metallic accent, generous air, thin lines, and typography that does the talking. No neon, no glow overload, no busy equalizer grids.

## 1. Token System

```css
:root {
  --bg: #0B0B0D;          /* obsidian, never pure #000 */
  --bg-elev: #111114;      /* raised section */
  --bg-panel: rgba(255,255,255,.04);
  --ink: #F4EBDD;          /* cream white */
  --ink-muted: rgba(244,235,221,.62);
  --line: rgba(255,255,255,.10);
  --line-strong: rgba(255,255,255,.18);
  --accent: #E5B94C;       /* gold */
  --accent-deep: #B8913E;
  --radius: 16px;
  --shadow: 0 30px 80px rgba(0,0,0,.45);
  --font-display: "Cormorant Garamond", Georgia, serif;
  --font-text: "Inter", system-ui, sans-serif;
  --ease: cubic-bezier(.16, 1, .3, 1);
}
```
- Background gradients: `radial-gradient(120% 80% at 70% 0%, #141418 0%, #0B0B0D 55%)` + 3% noise overlay.
- Gold is a highlight, not a fill: use it for 1-2 words, a hairline, a small icon, a button border.
- Never pair gold with neon cyan/magenta (ruins the restraint).

## 2. Typography

| Role | Font | Size (desktop) | Details |
| --- | --- | --- | --- |
| Display H1 | Serif (Cormorant/Playfair/Instrument Serif) | clamp(3rem, 6.5vw, 6.5rem) | weight 400-500, line-height 0.98, tracking -0.01em |
| Section H2 | Same serif or grotesque | 36-56 px | line-height 1.1 |
| Eyebrow | Grotesque | 11-12 px uppercase | tracking +0.16em, gold or muted |
| Body | Grotesque (Inter/Manrope) | 16-18 px, LH 1.65 | max-width 62ch, ink-muted |
| Caption/meta | Grotesque / mono | 12-13 px | tracking +0.04em, 50% opacity |

Serif display + neutral grotesque body is the reliable luxury pairing. Avoid 3+ families.

## 3. Section Rhythm

1. **Hero**: headline + one image / product, huge air, small CTA.
2. **Statement** (manifesto): 2-3 lines of large serif on a plain background, centered or left in 7 cols.
3. **Capabilities / services**: 3-4 items in a hairline-divided list (not icon cards) - number, title, one line.
4. **Showcase**: 2-3 large images with generous margins, alternating layout.
5. **Proof**: one quote large serif with a small attribution; 2-3 metrics in tabular numerals.
6. **Pricing / offer**: 1-2 plans, minimal, one highlighted with a thin gold border.
7. **FAQ**: accordion with hairline dividers, no boxes.
8. **CTA**: full-bleed dark with a single line and one button.
9. **Footer**: columns, tiny type, legal, socials.

Section padding: 96-160 px desktop, 64-80 mobile; hairline dividers instead of cards.

## 4. Surfaces and Borders

- Glass: `background: rgba(255,255,255,.05); border: 1px solid rgba(255,255,255,.12); backdrop-filter: blur(20px) saturate(120%);` - use sparingly (nav, one card).
- Buttons: primary = cream fill with ink text (`#F4EBDD` on `#0B0B0D`); secondary = transparent with 1px line + hover border gold.
- Hover states: border brightens to 30%, subtle -2px translate, 180-240 ms ease-out.
- Avoid: box-shadow glows, 3D bevels, gradients on text, neon outlines.
- Border-radius: consistent 12-20 px for cards, 9999 px only for pills/tags.

## 5. Imagery and Texture

- Photography: low-key, warm highlights, deep blacks; unify with a slight warm grade and 3-5% grain.
- Product cut-outs with a radial gold glow behind (very soft, 8-15% opacity) - not a neon halo.
- Noise texture via SVG `feTurbulence` at 3-6% opacity over gradients to prevent banding.
- Hairline SVG ornaments (thin circles, crosshair marks, index numbers) instead of stock icons.

## 6. Motion

- Entrance: 500-700 ms, translateY 20-28 px + opacity, ease-out; stagger 60-90 ms.
- Scroll reveals with `IntersectionObserver` (once), threshold 0.15-0.25.
- One signature moment: a slow scale on the hero image, a marquee, or a number count-up. Not five.
- Hover transitions 180-240 ms; focus rings 2px offset 2px accent.
- `prefers-reduced-motion: reduce` -> all reveals static.

## 7. Mobile Polish

- Font sizes via `clamp()`; H1 min 2.4rem; body 16 px min.
- Tap targets >= 44x44 px; spacing between links >= 12 px.
- No hover-only info (mobile has no hover).
- Sections collapse to 1 column; images full-bleed minus 20 px margins.
- Nav: logo + single menu button; drawer full-screen dark, large links (24-32 px serif).
- Test 390x844: no horizontal scroll, no clipped serif descenders (`overflow: visible`), line-height okay.

## 8. Anti-Patterns

- Pure `#000` background + `#FFD700` gold = cheap casino look.
- Glow on every button and heading.
- 5 glass cards in a row with gradient icons.
- Gold gradient text over a black marble texture.
- Animation on scroll that delays content (text invisible until scrolled into view by JS - breaks no-JS).
- Tiny 12px body text with low contrast (fails WCAG).
- Stock photos of luxury cars/skyscrapers that have nothing to do with the offer.
- More than 2 CTA styles.

## 9. QA Checklist

1. Palette uses `#0B0B0D` / `#F4EBDD` / `#E5B94C` (or brand) - 3 colors + accent only.
2. Serif display + grotesque body; H1 clamps down to >= 2.4rem on mobile.
3. Section padding 96-160 px desktop, 64-80 px mobile; hairlines not cards.
4. Body contrast >= 4.5:1; muted text >= 60% opacity on dark still passes for large text.
5. Noise overlay on gradients (no banding).
6. Motion: 1 signature + subtle reveals; reduced-motion respected.
7. Mobile 390px: no horizontal scroll, tap targets >= 44 px.
8. LCP image optimized, fonts with `display=swap` and preload for the display face.
9. Focus-visible rings on all interactive elements.
10. Screenshot at 1440/768/390 reviewed.
