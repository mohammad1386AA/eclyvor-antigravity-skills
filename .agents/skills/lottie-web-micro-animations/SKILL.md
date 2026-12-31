---
name: lottie-web-micro-animations
description: Creates and integrates Lottie micro-animations for web - preparing After Effects/Bodymovin exports, optimizing file size, lottie-web player setup, scroll/visibility triggers, reduced-motion accessibility and performance limits.
---

# Lottie Web Micro-Animations

Lottie = **vector motion as JSON**. Great for icons, toggles, success checks, empty states, loaders. Keep files small (< 100 KB for icons), limit complexity, and always respect `prefers-reduced-motion`.

## 1. Authoring Rules in After Effects (for Bodymovin/LottieFiles plugin)

- Only supported properties: transforms (position, scale, rotate, opacity), shape paths (with same vertex count for morphs), trim paths, masks (no feather), solid layers, text (avoid; use shape paths or static SVG), gradients (supported), precomps, matte (alpha/luma supported with limits).
- Avoid: effects like Blur, Glow, Drop Shadow (not exported), expressions (mostly unsupported), 3D layers, time remapping, motion blur, image sequences.
- **Bake** what you need: use "Convert Expression to Keyframes" before export; simplify paths to the minimum vertices.
- Frame rate 30 or 60; composition duration <= 2-4s for a micro-interaction.
- Name layers meaningfully; one comp per animation (no giant master comp of 20 scenes for web).

## 2. Export and Optimization

1. LottieFiles plugin (or Bodymovin) -> export JSON, `include in json: all` for a single self-contained file.
2. Compress: run the JSON through a Lottie optimizer (LottieFiles web optimizer) - remove unused layers, round numbers to 2 decimals, merge paths.
3. Target sizes: icon <= 30-80 KB, loader <= 60 KB, hero illustration <= 300 KB.
4. If a file is > 500 KB, simplify: fewer path points, fewer gradient stops, shorter duration, fewer layers.
5. For large scenes, use `lottie_light` (no expressions) and pre-load, or render to a `<video>` with WebM alpha as fallback.

## 3. Web Integration (lottie-web)

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/lottie-web/5.12.2/lottie_light.min.js"></script>
<div id="check" style="width:64px;height:64px"></div>
<script>
  const anim = lottie.loadAnimation({
    container: document.getElementById("check"),
    renderer: "svg",          // svg for crisp icons; canvas for big/scrolly animations
    loop: false,
    autoplay: false,
    path: "/animations/check.json",
  });
  // trigger when the element enters the viewport
  new IntersectionObserver((entries, obs) => {
    entries.forEach((e) => {
      if (e.isIntersecting) { anim.play(); obs.disconnect(); }
    });
  }, { threshold: 0.4 }).observe(document.getElementById("check"));
</script>
```

- React: `lottie-react` (`<Lottie animationData={data} loop={false} />`); Next.js: dynamic import with `ssr:false` or `lottie-react` client component.
- Import the JSON as a module (`import data from "./check.json"`) to avoid an extra fetch; or `path` for caching.
- `renderer: "svg"` for small icons and animation speed; `"canvas"` for big complex animations (e.g. full-width background) - canvas can be faster but less crisp at DPR.
- Use `rendererSettings: { preserveAspectRatio: "xMidYMid meet", progressiveLoad: true, className: "lottie" }`.

## 4. Interaction Triggers

| Trigger | Implementation |
| --- | --- |
| In-view | `IntersectionObserver` threshold 0.25-0.5 |
| Hover | `mouseenter` -> `anim.goToAndPlay(0, true)`, `mouseleave` -> reverse via `setDirection(-1)` + `play()` |
| Click/toggle | `anim.setDirection(...)`; for a toggle use segments: `playSegments([0,30], true)` / `[30,60]` |
| Scroll scrubbing | `lottie-interactivity` or `anim.goToAndStop(progress * totalFrames, true)` in a scroll listener (throttle with rAF) |
| Loading state | loop loader; on finish `anim.destroy()` or swap to a check animation |
| Hover-once (button) | `mouseenter` play once; then `goToAndStop(lastFrame, true)` |

- `useSubframe = true` in `goToAndStop` for smooth scrubbing.
- Set `anim.setSpeed(1.0)`; for UI, 0.9-1.1 is usually right.

## 5. Reduced Motion and Performance

```css
@media (prefers-reduced-motion: reduce) { .lottie { display: none; } .lottie-static { display: block; } }
```
- Detect in JS: `window.matchMedia("(prefers-reduced-motion: reduce)").matches` -> load a static SVG/poster frame instead of the animation.
- Limit concurrent playing animations on one page: **<= 3** looping animations; pause off-screen ones (`anim.pause()` when out of view via IntersectionObserver).
- `will-change: transform` sparingly; use `autoPlay: false` for anything below the fold.
- SVG renderer creates many DOM nodes for complex art: if the page has 10+ lotties, use canvas or convert some to static SVGs.
- Destroy animations on component unmount (`anim.destroy()`) to free memory (React: cleanup in `useEffect`).

## 6. Common Fixes

| Problem | Cause | Fix |
| --- | --- | --- |
| Animation blank in Safari | unsupported feature (blur/mask feather) | re-export with supported shapes |
| Different colors than AE | color profile/gradient export | check "Gradients" export & hex values |
| File 3 MB | images/footage embedded | replace with vectors; convert to SVG/paths |
| Janky on scroll | many SVG layers | canvas renderer or pre-render to video |
| Only plays once and disappears | `autoplay:true` with `loop:false` at 100% | add `rendererSettings` or hold a poster |
| No animation in `lottie_light` | file uses expressions | export without expressions or use full `lottie.min.js` |

## 7. Anti-Patterns

- Using Lottie for big video-like backgrounds (use WebM/video or CSS).
- Exporting AE effects (glow/shadow/blur) that silently drop out.
- 1+ MB JSON for an icon.
- Autoplaying 10 looping animations at once (battery drain, jank).
- Ignoring `prefers-reduced-motion`.
- Loading animation JSON from a slow CDN blocking LCP; preload critical ones.
- Editing Lottie JSON by hand to tweak shape paths (break vertices).
- Not testing in Safari/iOS (mask & gradient differences).

## 8. QA Checklist

1. File <= size targets (icon 80 KB, loader 60 KB, hero 300 KB).
2. Only supported AE properties used; no effects/expressions.
3. Plays on trigger (in-view/hover/click) and holds the final frame.
4. `prefers-reduced-motion` shows a static fallback.
5. Off-screen animations are paused; max 3 playing concurrently.
6. Verified on Chrome, Safari/iOS, Firefox (colors, gradients, masks).
7. Component unmount calls `anim.destroy()`.
8. No layout shift on load (container has fixed width/height/aspect-ratio).
