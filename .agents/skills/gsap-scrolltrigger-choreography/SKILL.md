---
name: gsap-scrolltrigger-choreography
description: Implements GSAP ScrollTrigger choreography properly - timeline setup, scrub vs trigger, pinning, stagger, responsive matchMedia, cleanup in React, and performance rules. Includes copy-paste patterns for reveals, pinned scenes, horizontal scroll and counters.
---

# GSAP ScrollTrigger Choreography

ScrollTrigger should feel like **a film timeline scrubbed by the scrollbar**, not a bag of independent pop-ins. Use `gsap.timeline({ scrollTrigger })` per scene, keep the scroll math simple, and always clean up (React) and handle reduced motion.

## 1. Setup

```js
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
gsap.registerPlugin(ScrollTrigger);

// avoid jumps on mobile address-bar resize
ScrollTrigger.config({ ignoreMobileResize: true });
```

## 2. Pattern A: Reveal on Enter (once)

```js
gsap.utils.toArray("[data-reveal]").forEach((el) => {
  gsap.from(el, {
    y: 28, opacity: 0, duration: 0.8, ease: "power3.out",
    scrollTrigger: { trigger: el, start: "top 82%", once: true },
  });
});
```
Stagger children of a container:
```js
gsap.from(".cards > *", {
  y: 32, opacity: 0, duration: 0.7, ease: "power3.out", stagger: 0.08,
  scrollTrigger: { trigger: ".cards", start: "top 80%", once: true },
});
```

## 3. Pattern B: Pinned Scene With Scrub

```js
const tl = gsap.timeline({
  scrollTrigger: {
    trigger: ".scene",
    start: "top top",
    end: "+=150%",      // 1.5 viewport heights of scroll
    pin: true,
    scrub: 0.6,         // smooth scrubbing (number = catch-up seconds)
    anticipatePin: 1,
    invalidateOnRefresh: true,
  },
});
tl.to(".visual", { scale: 1.15, ease: "none" }, 0)
  .to(".step-1", { opacity: 0, y: -20 }, 0.15)
  .to(".step-2", { opacity: 1, y: 0 }, 0.2)
  .from(".ui-highlight", { scaleX: 0, transformOrigin: "left center" }, 0.35)
  .to(".step-2", { opacity: 0 }, 0.6)
  .to(".step-3", { opacity: 1 }, 0.65);
```
- Timeline positions (0, 0.15, 0.2...) are fractions of the total scroll duration (0-1) so the design maps to scroll %.
- `scrub: true` = 1:1 locked to scroll; `scrub: 0.5-0.8` = slight smoothing (feels nicer, still responsive).
- Pin spacer adds layout height - account for it in anchors (`scroll-margin`).

## 4. Pattern C: Horizontal Scroll Section

```js
const track = document.querySelector(".track");
const distance = track.scrollWidth - window.innerWidth;
gsap.to(track, {
  x: -distance, ease: "none",
  scrollTrigger: {
    trigger: ".horizontal",
    start: "top top",
    end: () => "+=" + (track.scrollWidth - window.innerWidth),
    pin: true, scrub: 1, invalidateOnRefresh: true,
  },
});
```
- On mobile (< 768 px) usually disable horizontal and show a native horizontal snap scroller (better touch feel).
- Always recompute distance with a function for `end` so resize works.

## 5. Pattern D: Counters and Progress Bars

```js
gsap.to(el, {
  textContent: target, duration: 1.2, ease: "power2.out", snap: { textContent: 1 },
  scrollTrigger: { trigger: el, start: "top 85%", once: true },
  onUpdate() { el.textContent = Math.round(this.targets()[0].textContent).toLocaleString(); },
});
```
Progress bars: animate `scaleX` from 0 to 1 with `transformOrigin: "left"`.

## 6. Responsive With gsap.matchMedia (and cleanup)

```js
const mm = gsap.matchMedia();
mm.add("(min-width: 900px)", () => {
  const tl = gsap.timeline({ scrollTrigger: { trigger: ".scene", pin: true, scrub: 0.6, start: "top top", end: "+=120%" } });
  tl.to(".visual", { scale: 1.12, ease: "none" });
  return () => tl.kill();      // cleanup on breakpoint change
});
mm.add("(max-width: 899px)", () => {
  gsap.from(".cards > *", { y: 24, opacity: 0, stagger: 0.06,
    scrollTrigger: { trigger: ".cards", start: "top 85%", once: true } });
});
```
React:
```tsx
useLayoutEffect(() => {
  const ctx = gsap.context(() => { /* selectors scoped to ref */ }, ref);
  return () => ctx.revert();    // kills tweens + ScrollTriggers
}, []);
```
- Never create ScrollTriggers inside a loop without cleanup; in Next.js StrictMode effects run twice - `gsap.context` + `ctx.revert()` is the fix.
- After images/fonts load: `ScrollTrigger.refresh()`.

## 7. Reduced Motion and Refresh

```js
const reduce = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
if (reduce) { gsap.set("[data-reveal], .step-1, .step-2, .step-3", { opacity: 1, y: 0 }); }
else { /* animations */ }
ScrollTrigger.addEventListener("refreshInit", () => gsap.set(".js-pin", { clearProps: "all" }));
```
- `ScrollTrigger.refresh()` after any dynamic height change (accordion, lazy images, font load).
- Debounce resize; set `ignoreMobileResize: true`.

## 8. Performance Rules

- Only animate `transform` and `opacity` (plus `strokeDashoffset` for SVG); avoid width/height/top/left/filter.
- `will-change: transform` on pinned/scaled elements only; remove after animation if `once: true`.
- Limit `scrub` animations to a few elements per frame; too many GSAP tweens linked to scroll = jank on mobile.
- Use `fastScrollEnd: true` on long pinned scenes to resolve fast swipes gracefully.
- Lazy-load GSAP + ScrollTrigger (or bundle them anyway, ~50-70 KB min+gzip - acceptable for a rich page).

## 9. Anti-Patterns

- Creating ScrollTrigger without `once` for simple reveals (animations re-run when scrolling back up - usually unwanted).
- Separate timelines per element on one pinned scene (they drift out of sync) - use one timeline with position labels.
- `pin: true` on multiple consecutive elements without spacer management (layouts jump).
- Forgetting `invalidateOnRefresh` with function-based values (`end: () => ...`).
- Missing cleanup in React/Next (duplicated ScrollTriggers, ghost pins).
- Animating `left/top/width` on scroll.
- `scrub: true` with heavy `filter: blur` on full-screen layers.
- No reduced-motion path.
- Creating ScrollTriggers for elements in a `display:none` section or not yet rendered.

## 10. QA Checklist

1. Each scene uses one timeline with position labels; stagger for children.
2. `start/end` defined with functions when sizes are dynamic; `invalidateOnRefresh: true`.
3. `scrub: 0.5-0.8` on pinned scenes; `once: true` on reveals.
4. Pin spacing doesn't break anchors or the footer.
5. `gsap.matchMedia` for desktop/mobile differences; cleanup returned.
6. React: `gsap.context` inside `useLayoutEffect`, `ctx.revert()` on unmount.
7. `ScrollTrigger.refresh()` after images/fonts load (and `ignoreMobileResize`).
8. Reduced motion: static final states; animations skipped.
9. Only transform/opacity animated; 60 fps in DevTools Performance on 4x CPU throttle.
10. Mobile: horizontal section replaced with native scroll or works with touch; no pin jumps.
