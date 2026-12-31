---
name: css-glass-and-noise-textures
description: Creates modern glassmorphism surfaces and tactile noise/grain textures in CSS - backdrop-filter recipes, border highlights, inner shadows, SVG feTurbulence noise, grain overlays, performance caveats and accessibility contrast. Use for premium cards, navs, modals and dark UIs.
---

# CSS Glass & Noise Textures

Glass and grain add **material realism**. Glass needs three layers (blur, fill, edge) or it looks like a gray box; noise needs to be tiny and low-opacity or it looks like dirt.

## 1. The Glass Surface (3 layers)

```css
.glass {
  position: relative;
  background: rgba(255, 255, 255, 0.06);          /* 4-8% dark theme */
  backdrop-filter: blur(24px) saturate(130%);
  -webkit-backdrop-filter: blur(24px) saturate(130%);
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 20px;
  box-shadow: 0 24px 64px rgba(0, 0, 0, 0.4), inset 0 1px 0 rgba(255, 255, 255, 0.18);
  isolation: isolate;
}
.glass::before {                                   /* top-edge highlight */
  content: ""; position: absolute; inset: 0; border-radius: inherit; pointer-events: none;
  background: linear-gradient(180deg, rgba(255,255,255,.14), transparent 28%);
  mix-blend-mode: screen;
}
```
| Theme | Fill | Border | Text |
| --- | --- | --- | --- |
| Dark (obsidian) | rgba(255,255,255,.05-.08) | rgba(255,255,255,.10-.16) | #F4EBDD 90%+ |
| Light | rgba(255,255,255,.55-.7) | rgba(255,255,255,.8) | #111418 |
| Frosted nav | rgba(11,11,13,.55) + blur 20px | bottom 1px rgba(255,255,255,.08) | inherits |

- `backdrop-filter` blurs what's behind; it requires a **non-opaque background** and a stacking context (`isolation: isolate`) so children don't get blurred too.
- Safari: include `-webkit-backdrop-filter`; avoid `overflow: hidden` on an ancestor inside a sticky nav (breaks blur).
- Blur radii: 12-24 px cards, 20-40 px navs/modals; higher = heavier GPU cost.
- Fallback: `@supports not (backdrop-filter: blur(1px)) { .glass { background: rgba(20,20,24,.92); } }`

## 2. Glass Edge Details

- 1px border at 10-16% white; a brighter top edge (`inset 0 1px 0 rgba(255,255,255,.22)`) sells thickness.
- Optional inner dark shadow `inset 0 -1px 0 rgba(0,0,0,.35)` for a bevel.
- A diagonal specular sweep on hover (pseudo-element gradient, 600-900 ms) - once, not looping.
- Never stack glass on glass more than 2 deep (blur of blur = mud and low contrast).

## 3. Noise / Grain in CSS (SVG feTurbulence)

```css
.grain { position: relative; }
.grain::after {
  content: ""; position: absolute; inset: 0; pointer-events: none; z-index: 1;
  opacity: .05;                                   /* 3-8% */
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='160' height='160'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='2' stitchTiles='stitch'/%3E%3CfeColorMatrix type='saturate' values='0'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
  mix-blend-mode: overlay;                        /* or soft-light / multiply on light */
}
```
- `baseFrequency` 0.7-1.0 for fine grain, 0.3-0.6 for coarser paper grain; `numOctaves` 2-4.
- Tile size 120-200 px; fixed (no animation) - moving grain at 60 fps is expensive and distracting.
- Animated grain (optional): step the background-position every 2-3 frames with CSS `steps()` - subtle film feel, only on a small overlay.
- Apply to gradients to prevent banding (a 5% noise layer kills visible steps in dark gradients).
- Alternative: a tiny PNG (64x64, alpha) tiled - lighter than SVG filters on low-end mobile.

## 4. Texture Variants

| Texture | How | Use |
| --- | --- | --- |
| Paper grain | feTurbulence baseFrequency .5, soft-light 6-10% | editorial light themes |
| Halftone dots | `radial-gradient(circle, rgba(0,0,0,.25) 1px, transparent 1.5px) 0 0/8px 8px` at low opacity | retro/print accents |
| Fine grid | `linear-gradient(to right, rgba(255,255,255,.05) 1px, transparent 1px) 0 0/48px 48px` | tech/luxury backgrounds |
| Vignette | `radial-gradient(120% 80% at 50% 0, transparent 50%, rgba(0,0,0,.45))` | depth on dark heroes |
| Frost crackle | multiple layered noise layers at different scales | rarely - can look dirty |

## 5. Performance & Contrast

- `backdrop-filter` is expensive on large scrolling areas; use on navs/modals/small cards (<= 30% of viewport).
- On mobile, limit to 1-2 glass surfaces visible at a time; avoid blurring while scrolling lists.
- Text contrast on glass: the blurred background can be bright - add a dark fill (`rgba(0,0,0,.25-.4)`) behind text or use a near-solid fill when needed; check contrast on the brightest background content.
- `prefers-reduced-transparency: reduce` (supported in some browsers) -> solid backgrounds. Provide a solid fallback.
- Noise overlays should be `pointer-events: none` and `aria-hidden`.

## 6. Anti-Patterns

- Blur 60 px on 5 large cards in a scroll (mobile FPS drops).
- 0.25 alpha fill on a bright photo (text unreadable) without a scrim.
- White border 0.4 alpha (harsh outline).
- Glass on glass on glass.
- Noise at 20% opacity (looks like a dirty screen) or animated at 30 fps.
- `backdrop-filter` inside `overflow: hidden` parent + sticky nav (breaks in Safari).
- Missing `-webkit-backdrop-filter`.
- `mix-blend-mode` on text (contrast issues, GPU cost).

## 7. QA Checklist

1. Glass = fill + border + top-edge highlight + (optional) inner shadow, all present.
2. Blur 12-24 px cards / 20-40 px nav; `-webkit-` prefix included.
3. `@supports` fallback solid background for no-backdrop-filter.
4. Text contrast >= 4.5:1 against the brightest background behind the glass.
5. Noise opacity 3-8%, tile 120-200 px, `pointer-events:none`.
6. No more than 2 glass layers stacked; not on > 30% of scrolling viewport.
7. Mobile 4x CPU throttle: scroll is still smooth (no backdrop-filter on lists).
8. Gradients have a noise overlay (no banding on a dark screen).
