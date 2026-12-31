---
name: award-winning-hero-sections
description: Designs distinctive, high-craft landing hero sections that avoid AI-template clichés - asymmetric layouts, editorial typography, real composition (grid, scale contrast, negative space), motion restraint and above-the-fold copy. Use when building or redesigning the first screen of a site.
---
> **Global Taste Rule:** Always enforce root [AGENTS.md](../../../AGENTS.md) — anti-AI-slop, asymmetric human pacing, organic texture, zero template clichés.

# Award-Winning Hero Sections

An award-level hero is **composition first, decoration last**. It should look designed from across the room: a clear type hierarchy, one focal point, real negative space, and a deliberate grid. The default "centered gradient card with a glowing CTA" is the template to refuse.

## 1. Choose a Composition Archetype

| Archetype | Layout | Best for |
| --- | --- | --- |
| Editorial split | 7/5 columns, oversized headline left, image/object right, baseline-aligned | Studio, agency, portfolio |
| Type-as-hero | Full-width 120-200 px display headline, tiny metadata row, one image peeking | Product launch, manifesto |
| Off-grid overlap | Title overlaps image edge (mix-blend or cut-out subject) | Fashion, luxury, music |
| Bento intro | 2-3 asymmetric cards, one dominant 2x2 tile | SaaS feature-led |
| Wide-margin minimal | 12-column, content in center 6 columns, lots of air | Luxury, consulting |
| Scroll-takeover | First screen is a single still/film frame with minimal UI; scroll drives motion | Film, travel |

Pick ONE. Do not mix bento + editorial + 3D + cursor trail on the same hero.

## 2. Grid and Spacing System

- 12-column desktop grid, 24-32 px gutters, page margins 5-8vw (min 48 px).
- Baseline spacing scale 4/8: 4, 8, 12, 16, 24, 32, 48, 64, 96, 128, 192 px. Use only these.
- Vertical rhythm: padding-top >= 96-140 px below the nav (slice of air does more than a gradient).
- Content max-width: 1200-1360 px; text measure 45-75 characters per line.
- Mobile: 4-column grid, margins 20-24 px, stacked order: eyebrow -> headline -> sub -> CTA -> visual.

## 3. Typography (the main event)

- Display headline: clamp(2.6rem, 7-10vw, 7-9rem), line-height 0.92-1.02, letter-spacing -0.02em to -0.04em for grotesques; serif display can be tighter.
- Pair one display face with one neutral text face (e.g., Instrument Serif + Inter; Space Grotesk + IBM Plex Sans; Playfair Display + Manrope).
- Use an **unexpected detail**: a strikethrough word, an italic serif accent word in a sans headline, an inline SVG flourish, a superscript number, or a rotated label.
- Eyebrow: 11-13 px, uppercase, letter-spacing +0.14em, low-contrast color.
- Subcopy: 17-21 px, max 2 lines desktop, muted color (60-70% opacity of text).
- One primary CTA (filled), one secondary (text link with arrow). No 4-button row.

## 4. Color and Material

- Pick a palette of 3: background, ink, accent. Example dark: `#0B0B0D`, `#F4EBDD`, `#E5B94C`. Light: `#F4F1EA`, `#111418`, `#1F5C4A`.
- Accent used <= 3 places in the hero (one word, CTA, small detail). An accent everywhere is no accent.
- Texture over gradients: subtle noise (SVG feTurbulence at 4-8% opacity), paper grain, a fine 1px grid line, or a halftone dot pattern. Avoid blue-purple mesh gradients.
- Borders: 1px at 10-14% ink; dividers as hairline rules.
- Shadows: one soft ambient shadow (0 30px 80px rgba(0,0,0,.35)) instead of glow.

## 5. Imagery

- One strong image > four average ones. Real photography or a generated image with a consistent grade; avoid generic stock handshakes.
- Cut-out subject (PNG/WebP with alpha) overlapping type creates instant depth.
- Image treatment: consistent grade, slight grain, aspect ratio intentional (e.g., 4/5 portrait in a wide hero reads editorial).
- Lazy/priority: hero image with `fetchpriority="high"`, proper `width/height`, AVIF/WebP, `srcset` per breakpoint.

## 6. Motion (restraint wins awards)

- Entrance: 400-700 ms; stagger headline lines (40-80 ms), then sub, then CTA; translateY 16-24 px + opacity. Easing `cubic-bezier(0.16, 1, 0.3, 1)`.
- One continuous ambient motion: slow image scale 1.00 -> 1.04 over 12-20s, a marquee of client names, or a subtle hover parallax (<= 12 px).
- Cursor: default; if custom, a small dot with blend-difference, never a trailing smoke effect.
- Respect `prefers-reduced-motion`: disable transforms, show the final state.
- Avoid: 3D tilt cards following the mouse on the hero, typing effects on the headline, infinite bouncing arrows.

## 7. Copy Structure (above the fold)

1. Eyebrow (who/where): "Studio · Bandar Abbas" or "For video editors".
2. Headline: a concrete claim, not "Empower your digital journey". One idea, <= 10 words.
3. Subline: one sentence of proof (what you do + for whom + outcome).
4. Primary CTA: verb + object ("Start a project", "See the work").
5. Micro-trust row: logos, a stat, or "Free 20-min call" - small, quiet.

## 8. Anti-Patterns (instant template smell)

- Centered everything with a purple-blue gradient blob behind a glass card.
- A badge pill "✨ New · AI-powered" above a headline.
- Three feature cards with generic icons right under the fold.
- Emoji in headings, glow on buttons, gradient text.
- 6 fonts / 4 weights / 5 font sizes scattered.
- Auto-playing carousel with dots and a 5s timer.
- Stock photo of "diverse team around a laptop".
- Hamburger menu on desktop with only 3 links.

## 9. QA Checklist

1. Squint / 2m test: one focal point and clear hierarchy.
2. Headline is readable at 360 px width (no orphan single word); line-height <= 1.05 for display.
3. Only 3 colors + 1 accent; accent used <= 3 times.
4. All spacing from the 4/8 scale; vertical air below nav >= 96 px.
5. CTA visible without scrolling at 1366x768 and 390x844.
6. Hero LCP image optimized (AVIF/WebP, width/height, priority) and LCP < 2.5s.
7. Motion respects `prefers-reduced-motion`; no jank on low-end mobile.
8. Contrast >= 4.5:1 for body, 3:1 for large display; focus ring visible.
9. No more than one motion idea + one ambient detail.
10. Screenshot at 1440, 768, 390 - the composition holds at all three.
