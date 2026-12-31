---
name: svg-path-draw-motion
description: Animates SVG line drawings and path reveals (logo draws, underline sweeps, map strokes, icon line art) with CSS stroke-dashoffset or JS (GSAP/Motion One) - pathLength normalization, easing, stagger and export. Use for hero line art, loaders and explainer diagrams on the web.
---

# SVG Path Draw Motion

The line-draw effect is **one trick done right**: `stroke-dasharray = pathLength`, `stroke-dashoffset = pathLength -> 0`. The craft is in normalizing `pathLength`, staggering paths, easing, and combining with the fill reveal at the end.

## 1. The Core CSS Technique

```html
<svg viewBox="0 0 420 120" class="draw" fill="none" stroke="#E5B94C" stroke-width="4" stroke-linecap="round" stroke-linejoin="round">
  <path pathLength="1" d="M10 80 C 90 10, 180 130, 260 60 S 380 40, 410 70" />
</svg>
```
```css
.draw path {
  stroke-dasharray: 1;        /* pathLength=1 normalizes every path to 1 */
  stroke-dashoffset: 1;
  animation: draw 1.6s cubic-bezier(.65,0,.35,1) forwards;
}
@keyframes draw { to { stroke-dashoffset: 0; } }
```

- `pathLength="1"` is the trick that makes multiple paths (different true lengths) animate at the same visual rate with a single keyframe. (Supported in all modern browsers.)
- Stagger multiple paths: `animation-delay: calc(var(--i) * 120ms)` or `nth-child`.
- Fill reveal after the stroke: a second `@keyframes` fading `fill-opacity` 0 -> 1 starting at 70-85% of the draw duration (the stroke "closes" then the fill floods in).
- Cap the stroke end: `stroke-linecap: round; stroke-linejoin: round` for a hand-drawn feel; set `vector-effect: non-scaling-stroke` to keep the stroke width constant while the SVG scales.

## 2. Preparing Clean Paths (Illustrator/Figma)

- Expand strokes -> outline path (if you want filled shapes) or keep strokes for line draw.
- **Avoid** `<rect>`, `<circle>`, `<line>` for the main draw (they animate via dashoffset too but corners render oddly) - convert to `<path>` so dash math is predictable. Exception: a circle with `pathLength="1"` draws a nice ring.
- Simplify vertices (Illustrator: Object > Path > Simplify; Figma: vector simplify); fewer points = smoother motion.
- One compound path (all lines connected) can draw from one end to the other; separate paths let you stagger.
- Remove hidden/duplicate points; make sure direction is consistent (a reversed path draws backwards).

## 3. GSAP Version (stagger + controls)

```js
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
gsap.registerPlugin(ScrollTrigger);

gsap.set(".logo path", { strokeDasharray: 1, strokeDashoffset: 1 }); // with pathLength="1"
gsap.to(".logo path", {
  strokeDashoffset: 0,
  duration: 1.4,
  ease: "power2.inOut",
  stagger: 0.12,
  scrollTrigger: { trigger: ".logo", start: "top 70%", once: true },
  onComplete: () => gsap.to(".logo path", { fillOpacity: 1, duration: 0.5, ease: "power1.out" }),
});
```

- Without `pathLength`: `const len = path.getTotalLength(); gsap.set(path, {strokeDasharray: len, strokeDashoffset: len}); gsap.to(path, {strokeDashoffset: 0})`.
- Motion One / Framer Motion equivalent: `animate(path, { strokeDashoffset: [1, 0] }, { duration: 1.4, delay: i * 0.12, easing: [0.65,0,0.35,1] })`.
- Reduced motion: check `matchMedia("(prefers-reduced-motion: reduce)")` and set the final state immediately.

## 4. Scroll-Scrubbed Draw

- Use ScrollTrigger `scrub: 0.6` or a scroll listener mapping progress to `strokeDashoffset = 1 - progress`.
- The draw should complete by 60-70% of the section scroll, leaving room to see the final state.
- Pin the SVG or let it scroll normally; don't combine pin + long scrub on mobile without testing (iOS Safari address bar resize).
- For a map route: draw region by region with separate paths and stagger the start.

## 5. Stacking Effects (draw + extras)

| Extra | How | Note |
| --- | --- | --- |
| Moving dot along path | CSS `offset-path: path("...")` + `offset-distance` 0% -> 100% | Modern browsers; fallback to GSAP MotionPath |
| Glow on the drawing tip | duplicate path with `filter: drop-shadow(0 0 6px accent)` + `stroke-dashoffset` trick on a short dash | Lens glow = a short dash `stroke-dasharray: 0.05 1` moving by offset |
| Gradient stroke | `<linearGradient>` + `stroke="url(#g)"` | Gradient stays fixed in SVG space; animate `gradientTransform` for a shimmer |
| Sketchy feel | `feTurbulence` + `feDisplacementMap` filter (subtle, 2-4) | Can be expensive; apply on small icons only |
| Drawing hand/pen | overlay a pen icon at the path tip via `getPointAtLength(progress * len)` in JS | Requires rAF loop or GSAP's `progress` |

## 6. Performance and Delivery

- Keep SVGs inline (not `<img>`) so CSS/JS can animate their paths.
- Set explicit `width`/`height` or `aspect-ratio` on the container to avoid CLS.
- Animate only `stroke-dashoffset` (compositor-friendly enough for small paths); avoid animating `d` attributes on large art - use path morph libraries only on tiny icons.
- Optimize with SVGO (remove metadata, round path data to 1-2 decimals); a logo should be < 5-15 KB.
- For a complex illustration (> 50 paths), use a single compound path for the outline or a sprite/mask pre-render.

## 7. Anti-Patterns

- Dash values hard-coded from one path length used for all (different paths draw at different speeds or stop short).
- Very long draw time (3s+) on a hero - users scroll before it finishes.
- `stroke-dasharray: 1000` on paths whose length is 200 (delays the draw in the first half).
- Animating a filled shape's `stroke-dashoffset` (no visible effect if there's no stroke).
- Reversed path direction making an "erasing" effect by accident.
- Drawing 1000-vertex organic illustrations per frame (jank on mobile).
- Missing reduced-motion fallback (leaves paths invisible at `dashoffset: 1`).
- Using JS `getTotalLength` on hidden (`display:none`) SVG (returns 0).

## 8. QA Checklist

1. Every path has `pathLength="1"` (or measured true length via JS) for consistent draw.
2. Draw duration 0.8-2.0s; stagger 60-150 ms per path.
3. Fill/opacity reveal starts at 70-85% of the stroke duration.
4. Reversed-direction paths checked (line should grow from the intended start).
5. Reduced-motion sets the final state instantly.
6. No CLS: container has explicit dimensions/aspect-ratio.
7. Paths prepared as `<path>` (not rect/circle) except simple rings.
8. Tested on iOS Safari + Chrome; SVG optimized with SVGO < 15 KB.
