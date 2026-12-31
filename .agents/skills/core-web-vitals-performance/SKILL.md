---
name: core-web-vitals-performance
description: Diagnoses and fixes Core Web Vitals (LCP, INP, CLS) and general frontend performance - measurement with CrUX/Lighthouse/WebPageTest, image/font/JS/CSS budgets, common fixes with code, and a performance checklist. Use when a site feels slow or PageSpeed scores are low.
---

# Core Web Vitals Performance

Targets (75th percentile, mobile): **LCP <= 2.5 s, INP <= 200 ms, CLS <= 0.1**. Optimize the critical path first: the LCP image, the fonts, the JS that blocks hydration. Everything else is secondary.

## 1. Measure Before You Change

- Field data: PageSpeed Insights (CrUX), Chrome UX Report API, `web-vitals` JS library -> send LCP/INP/CLS to analytics.
- Lab data: Lighthouse (mobile throttling), Chrome DevTools Performance panel, WebPageTest (throttled 4G, Moto G4-class).
- Record the top 3 LCP candidates, the longest tasks (> 50 ms) during load, and layout shift sources.
- Run a baseline before and after each change; keep a spreadsheet of scores + LCP element.

```js
import { onLCP, onINP, onCLS } from "web-vitals";
onLCP(console.log); onINP(console.log); onCLS(console.log);
```

## 2. LCP (Largest Contentful Paint)

Usually the hero image, heading, or video poster.
- **Find the element**: DevTools Performance -> Timings, or Lighthouse "Largest Contentful Paint element".
- Image fixes: AVIF/WebP with `srcset` + `sizes`, correct dimensions, no upscaling; `fetchpriority="high"` on the hero (do NOT lazy-load the LCP image); preload it: `<link rel="preload" as="image" href="hero.avif" imagesrcset="..." fetchpriority="high">`.
- Never use CSS `background-image` for the LCP image (discovery is delayed) - use `<img>`/`<picture>`.
- TTFB: CDN/caching at edge, server response < 200-500 ms; static generation/prefetching.
- Fonts: `font-display: optional|swap`; preload one critical font; use `size-adjust` fallback metrics to avoid swap shift; self-host woff2 subset.
- Render-blocking CSS/JS: inline critical CSS (above-the-fold), async/defer the rest; remove unused CSS (PurgeCSS/Tailwind JIT).
- SSR/SSG so the LCP text exists in HTML (no client-only rendering for the hero).
- Third-party blocking (chat widgets, tag managers): load after interaction or with `defer`/`requestIdleCallback`.

## 3. INP (Interaction to Next Paint)

INP replaced FID: it measures the latency from a user interaction to the next painted frame (worst-case interaction, ~98th percentile).
- Find long tasks: Performance panel "Long tasks" / "Interactions" track; `PerformanceObserver({ type: "longtask" })`.
- Break up long JS tasks: `scheduler.yield()` (or `setTimeout(0)`/`requestIdleCallback`) between chunks; yield before rendering heavy lists.
- Reduce JS: code-split per route with dynamic `import()`, tree-shake, drop heavy libs (moment -> date-fns; lodash -> native), defer analytics.
- Keep initial JS <= 150-170 KB gzipped for a marketing page; <= 300 KB for an app shell.
- Debounce/throttle input handlers; avoid reading layout (`offsetHeight`) inside handlers (forced reflow); use `requestAnimationFrame` for visual updates.
- Precompute heavy work; move to a Web Worker (search indexing, parsing, image processing).
- UI feedback: show pressed/loading state immediately (see micro-interactions) so the user perceives response while the handler runs.
- Avoid re-rendering large DOM trees on state change (React: memo/splitting state; `content-visibility: auto` for offscreen).

## 4. CLS (Cumulative Layout Shift)

- Fixed `width`/`height` or `aspect-ratio` on images, videos, iframes, ad slots.
- Reserve space for dynamic content (banners, cookie bars, toast) - never push content down after load.
- Fonts: `size-adjust` fallback metrics + `font-display: optional|swap`; don't inject web fonts after LCP without matched metrics.
- Avoid inserting DOM above existing content (infinite scroll should append below; new alerts should overlay, not shift).
- CSS transforms don't cause CLS (use transform for entrance animations instead of top/height).
- Third-party embeds: wrap in a fixed-aspect container.
- Check sources: Performance panel "Layout shift culprits" / Layout Instability API.

## 5. Budgets and Checklists

| Resource | Budget (marketing page, mobile) |
| --- | --- |
| HTML | <= 30 KB (gzip) |
| CSS | <= 50 KB (gzip), critical inline <= 14 KB |
| JS initial | <= 170 KB (gzip), < 300 KB app |
| Images (above fold) | <= 300-400 KB total, hero <= 150 KB |
| Fonts | 1-2 files, <= 120 KB total (subset) |
| Third-party scripts | <= 2 blocking none; total <= 100 KB |
| Requests | <= 40 initial |

## 6. Fix Recipes (quick wins by impact)

1. Hero `<img fetchpriority="high" decoding="async">` + preload + AVIF/WebP + right `sizes` -> biggest LCP win.
2. Inline critical CSS + defer non-critical CSS/JS -> LCP 300-800 ms.
3. Remove unused JS/imports; route-level code splitting -> INP + LCP.
4. `content-visibility: auto` on below-fold sections -> INP/rendering.
5. `font-display: swap` + preload 1 font + fallback metrics -> CLS/LCP.
6. width/height on all media -> CLS.
7. Defer third-party tag manager until interaction/idle.
8. Server-side caching/CDN; compress with Brotli.

## 7. Anti-Patterns

- Optimizing Lighthouse score instead of field metrics (lab vs CrUX differ).
- Lazy-loading the LCP image ("LCP image has loading=lazy").
- Loading a 2 MB hero JPEG.
- Giant JS bundles for a landing page (React app for static content).
- Fonts loaded from Google Fonts without preconnect/preload; 5 weights.
- Third-party chat widget blocking hydration.
- Carousels/ads injecting above content after load.
- `will-change` on hundreds of elements.
- Measuring only on desktop/fast Wi-Fi.

## 8. QA Checklist

1. Field: LCP <= 2.5 s, INP <= 200 ms, CLS <= 0.1 (75th percentile mobile).
2. Lab: Lighthouse mobile perf >= 90 for marketing pages; LCP element identified and prioritized.
3. Hero image: AVIF/WebP, srcset/sizes, dimensions, fetchpriority high, preloaded; not lazy; not a CSS background.
4. Fonts: <= 2, woff2 subset, display swap/optional, preload 1, fallback metrics (no CLS).
5. Critical CSS inline; non-critical deferred; unused CSS purged.
6. JS: initial <= 170 KB gzip; route-level splitting; no heavy libs on the critical path; long tasks < 50 ms during load.
7. Third-parties deferred until idle/interaction.
8. CLS sources fixed: media dimensions, no injected banners above content.
9. INP: handlers yield (`scheduler.yield`), feedback within 100 ms visible.
10. Budget table checked in a build analyzer (source-map-explorer / bundlesize CI).
