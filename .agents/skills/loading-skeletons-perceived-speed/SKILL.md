---
name: loading-skeletons-perceived-speed
description: Reduces perceived wait time with skeletons, shimmer, optimistic UI, progressive loading and honest progress - plus when NOT to use a spinner. Covers layout-matching skeletons, accessibility (aria-busy, reduced motion) and timing thresholds. Use for dashboards, feeds and slow APIs.
---

# Loading Skeletons & Perceived Speed

Perceived performance is **how long the wait feels**. People notice uncertainty more than duration. A shape-matching skeleton + fast first paint makes a 2s load feel like 0.8s; a spinner on a blank page makes 1s feel like 3s.

## 1. Timing Thresholds (when to show what)

| Wait | Pattern |
| --- | --- |
| < 100 ms | show nothing (no flash) |
| 100-300 ms | subtle opacity/placeholder transition |
| 300 ms-1 s | skeleton with fixed layout |
| 1-3 s | skeleton + progress hint ("Loading reviews…") |
| > 3 s | progress with stages or a determinate bar; offer retry at 10-15 s |
| Known static layout | skeleton rendered in HTML/SSR (no spinner at all) |

- Never flash a spinner for < 200 ms (use a 150-200 ms delay before showing it).
- Keep the skeleton visible at least 300 ms to avoid a jarring flash of real content.

## 2. Skeleton Rules (match the final layout)

- Skeleton blocks must match the real content's **size, position, count and aspect ratio** (a card skeleton uses the same grid and image ratio).
- Use the same container padding/border-radius as the final card so there's zero layout shift when content arrives.
- A page should reveal in **stages**: shell (nav/sidebar) immediately -> header/title (text) -> cards (skeleton) -> details. Don't block the whole screen on the slowest query.
- Prefer **static** skeletons for static layouts (SSR HTML); JS-rendered skeletons only for client-side fetches.
- Keep text skeletons as 2-3 lines with varied widths (80-100%, 92%, 60%), height 0.8-1em, radius 4-6 px.
- Animation: shimmer (gradient sweep 1.2-1.6 s, infinite) or a subtle pulse (opacity 0.45 <-> 0.75, 1.4 s). One style only; respect reduced motion (static gray).

```css
.skeleton {
  background: linear-gradient(90deg, rgba(255,255,255,.06) 25%, rgba(255,255,255,.12) 37%, rgba(255,255,255,.06) 63%);
  background-size: 400% 100%;
  animation: shimmer 1.4s ease infinite;
  border-radius: 6px;
}
@keyframes shimmer { 0% { background-position: 100% 0; } 100% { background-position: 0 0; } }
@media (prefers-reduced-motion: reduce) { .skeleton { animation: none; } }
```

## 3. Layout Stability (CLS = 0)

- Reserve space: skeleton `min-height` == final card height (or `aspect-ratio` on the image block).
- Avoid skeleton -> content height jumps: if text length varies, clamp to a fixed number of lines (`line-clamp: 3`).
- Reserve image dimensions with `width/height` / `aspect-ratio`.
- Don't insert banners/toasts above content while loading.

## 4. Progressive Loading Patterns

- **Above-the-fold priority**: load the hero and first 2 rows first; defer below-fold widgets (reviews, recommendations) with lazy `<Suspense>` or `content-visibility: auto`.
- **Stale-while-revalidate**: show cached content immediately, refresh in the background with a small "updating" indicator.
- **Optimistic UI**: for toggles/likes/adding items, update the UI instantly; revert with a toast if the request fails.
- **Streaming SSR (React Suspense)**: send the shell first; stream slow sections with their own skeletons.
- **Skeleton -> content transition**: crossfade 120-180 ms; don't animate cards flying in one by one for more than 300 ms total.

## 5. Progress and Honesty

- Determinate bar for known progress (uploads, multi-step jobs): `progress` with percentage; update at least every 200-500 ms.
- Unknown-duration work: staged messages ("Connecting -> Fetching data -> Almost there") are honest and engaging.
- Never lie with a fake progress that reaches 90% and stops; users notice.
- On error/timeout: replace the skeleton with a clear error state + "Try again" (also `role="alert"`).

## 6. Accessibility

- Skeleton containers: `aria-busy="true"`; the skeleton itself `aria-hidden="true"` (decorative).
- Announce completion with a polite `aria-live` region or move focus if the page changed entirely.
- Don't trap focus in a loading state; provide a skip/cancel if wait > 5 s.
- Reduced motion: static skeleton (no shimmer); no skeleton-to-content slide animations.
- Loading button states cover `aria-busy` (see `micro-interactions-button-states`).

## 7. Performance Requirements

- The skeleton must be **cheap**: CSS gradient/text blocks, no images, no heavy libraries; inline critical CSS so it paints with the shell.
- On slow networks (Fast 3G throttling), the shell + skeleton should paint in < 1 s.
- Avoid long tasks blocking paint: defer non-critical JS (`defer`/dynamic import), hydrate after first paint.
- LCP: the skeleton is not the LCP element; make sure the real hero image/text is prioritized (not hidden behind JS).

## 8. Anti-Patterns

- Full-screen centered spinner on a page whose layout is already known.
- Skeleton shapes that don't match content (jump when loaded).
- Shimmer on the entire page (10 animated elements) - GPU/battery drain.
- Showing a spinner for 50 ms then content (flash).
- Fake progress bars or spinners that never end (no timeout).
- Loading every widget at once (the whole page blocked on the slowest API) - lazy-load below the fold.
- Skeleton without `aria-busy`/`aria-hidden` (screen readers read empty structure).
- Hiding content behind JS with no SSR/skeleton (blank white page during load).

## 9. QA Checklist

1. Timing thresholds followed: no spinner < 200 ms, skeleton 300 ms-1 s, staged info > 1 s.
2. Skeleton silhouettes match final layout (count, aspect, padding, radius) - CLS = 0 on load.
3. One animation style (shimmer or pulse), 1.2-1.6 s; reduced motion static.
4. Progressive loading: shell first, below-fold lazy.
5. Crossfade skeleton -> content 120-180 ms; content stagger <= 300 ms.
6. Error state replaces skeleton with a message + retry; timeout 10-15 s.
7. `aria-busy` on the container, `aria-hidden` on the skeleton, completion announced.
8. Throttled Fast 3G: shell + skeleton paint < 1 s; LCP element not blocked by JS.
9. Determinate progress for known jobs; no fake 90% progress.
10. Tested on a real mid-range phone (not just desktop DevTools).
