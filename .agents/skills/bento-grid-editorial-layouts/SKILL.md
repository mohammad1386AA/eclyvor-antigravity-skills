---
name: bento-grid-editorial-layouts
description: Designs bento-grid and editorial layouts that look intentional - asymmetric grids, tile hierarchy, varied media types, text/image balance, responsive collapse rules and anti-template rules. Use for feature overviews, portfolios, homepages and app showcase sections.
---

# Bento Grid Editorial Layouts

Bento works when the **hierarchy is unmistakable**: one hero tile, a few medium tiles, several small ones - not 12 identical squares. Treat it like a magazine spread: vary media, vary size, align to a strict grid.

## 1. Grid Definition

- Desktop: 12-column grid, 16-24 px gap, container 1200-1360 px.
- Tiles span: 6x2 (hero), 3x2, 3x1, 4x1, 2x1, 6x1 etc. Heights on a 4-or-8px baseline; typical row unit 120-160 px.
- Mobile: collapse to a 1 or 2-column stack; the hero tile first.
- Use CSS Grid with named areas for the layout (explicit, readable), and `grid-auto-flow: dense` only if the order stays sensible.

```css
.bento { display: grid; grid-template-columns: repeat(12, 1fr); gap: 20px; grid-auto-rows: 140px; }
.bento .hero   { grid-column: span 6; grid-row: span 2; }
.bento .wide   { grid-column: span 6; }
.bento .tall   { grid-column: span 3; grid-row: span 2; }
.bento .small  { grid-column: span 3; }
@media (max-width: 860px) {
  .bento { grid-template-columns: 1fr; grid-auto-rows: auto; }
  .bento > * { grid-column: 1 / -1; grid-row: auto; }
}
```

## 2. Tile Hierarchy Rules

| Tier | Share of area | Count | Content |
| --- | --- | --- | --- |
| Hero | 30-40% | 1 | Product shot / video / big stat |
| Secondary | 40% | 2-3 | Feature with illustration or short copy |
| Detail | 15-20% | 3-6 | Icon + one line, metric, quote |
| Accent | <= 5% | 1-2 | Small color block, tag, micro-copy |

- Never more than 2 tiles with the same size AND same content type adjacent.
- Balance: alternate image-heavy and text-heavy tiles; keep the visual weight diagonal (hero top-left, heavy items at the opposite corner).
- At least one tile with a non-rectangular internal element (circle image, cut-out object, chart) to break the boxiness.

## 3. Tile Content Variety

Mix at least 4 of these: photo, product render, UI screenshot, line chart/mini-graph, big number + label, short quote, animated loop/video, icon + 1-line, mini-calculator/badge.
- Typography inside tiles: title 18-24 px, body 14-16 px muted; hero tile can go 32-48 px display.
- Padding inside tiles: 20-28 px; text aligned to top-left or bottom-left consistently per row.
- Media: `object-fit: cover`, consistent radius (16-20 px), subtle inner 1px hairline border (rgba white 8-12%) on dark.

## 4. Visual Style Options

| Style | Background | Tile | Border | Accent |
| --- | --- | --- | --- | --- |
| Obsidian glass | #0B0B0D | rgba(255,255,255,.04-06) + blur 16px | 1px rgba(255,255,255,.10) | #E5B94C |
| Editorial paper | #F4F1EA | #FFFFFF | 1px #E4DFD3 | one deep color |
| Monochrome | #111 | #1A1A1A | none | white only |
| Soft product | #F6F7F9 | #FFF + shadow | none | brand |

- One hover behavior: border brightens + tile lifts 2px (200 ms). Not a 3D tilt per tile.
- Subtle noise/grain at 3-5% on dark to prevent banding.

## 5. Responsive Rules

- 1024-1199: 10-col grid or reduce spans proportionally; 12-col with 16px gap is fine.
- 640-1023: 6-col grid; hero spans 6, others span 3 or 6.
- < 640: single column, all tiles auto height; min-height 160 px for media tiles; hero first.
- Keep the hero tile within the first viewport (above the fold) on mobile.
- Don't reorder content with `grid-auto-flow: dense` on mobile (breaks reading order/accessibility).

## 6. Accessibility & Performance

- Reading order = DOM order. If visually the hero is top-right but second in DOM, screen readers get the wrong order.
- Decorative icons `aria-hidden="true"`; images have meaningful alt (or empty if decorative).
- Animated tiles: pause when off-screen (IntersectionObserver), respect `prefers-reduced-motion`.
- Use `loading="lazy"` + `width/height` on non-hero images; hero image priority.
- No layout shift from fonts: `font-display: swap` with fallback metrics or `size-adjust`.

## 7. Anti-Patterns

- 12 equal squares (the "icon grid" trap - no hierarchy).
- Every tile the same glass card with a centered icon + 2 lines.
- Rainbow accents per tile (looks like a Notion template).
- Text overflow: fixed-height tile with 4-line body clipped.
- Nested scrollbars inside tiles.
- Dense grid reorder on mobile scrambling the story.
- Tiles that are just marketing banners (ads) filling half the grid.
- 3D tilt on every tile on mouse move.

## 8. QA Checklist

1. Hero tile 30-40% of area; clear hierarchy (sizes differ by >= 2x).
2. No more than 2 identical adjacent tiles (size + content).
3. Content mix: >= 4 media types; one non-rectangular element.
4. Padding 20-28 px; title 18-24 px (hero 32-48), body 14-16 px muted.
5. Mobile: 1 column, hero first, no dense reorder, no clipped text.
6. Keyboard focus visible; DOM order matches reading order.
7. Images: lazy + dimensions (non-hero), hero priority; no CLS.
8. Animated tiles paused off-screen; reduced-motion respected.
9. Hover: 1 behavior only, 200 ms.
10. Screenshot at 1440/1024/768/390.
