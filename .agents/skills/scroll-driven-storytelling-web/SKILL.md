---
name: scroll-driven-storytelling-web
description: Plans scroll-driven narrative websites - section choreography, sticky scenes, scroll-linked animation with CSS scroll-driven animations or JS, progress indicators, performance budgeting and reduced-motion/no-JS fallbacks. Use for product stories, case studies and interactive landing pages.
---

# Scroll-Driven Storytelling Web

A scroll story turns scrolling into a timeline: each scroll range **advances a scene** (pinned visual + changing text/state). The craft is in the **storyboard** (what changes at which scroll %) and in performance (transform/opacity only, no layout thrash).

## 1. Storyboard the Scroll Ranges First

Write a table before any code:

| Scene | Scroll range | Pinned visual | Text/overlay change | Transition |
| --- | --- | --- | --- | --- |
| 1 Intro | 0-100vh | Hero image | Headline 1 | fade |
| 2 Problem | 100-220vh | Sticky image A | Headline 2 | clip wipe |
| 3 Feature 1 | 220-340vh | Sticky UI screenshot | Callout 1 highlight | zoom 1.0->1.15 |
| 4 Feature 2 | 340-460vh | Sticky UI screenshot | Callout 2 | horizontal pan |
| 5 Result | 460-560vh | Final frame | CTA | fade + scale |

- Each scene should consume **100-160vh** of scroll (mobile: 80-120vh). Too long = boredom; too short = unreadable.
- 4-6 scenes max for a landing page; each scene one idea.
- Total page height 6-10 screens.

## 2. Implementation Options

| Approach | When | Notes |
| --- | --- | --- |
| CSS scroll-driven animations (`scroll-timeline`, `view-timeline`) | Simple progress/opacity transforms | Zero JS, Chrome/Edge 115+/Safari 26+; check Firefox support; provide fallback |
| `position: sticky` + JS progress | Pinned scenes with richer state | The workhorse; `IntersectionObserver` + rAF `scrollY` progress |
| GSAP ScrollTrigger | Complex timelines, pinning, scrub | Reliable across browsers, 30-50 KB; see `gsap-scrolltrigger-choreography` |
| Framer Motion `useScroll` | React projects | Small, declarative |
| Lottie/scroll-scrub video | Complex pre-rendered visuals | Heavy; fallback poster |

Sticky pattern:
```html
<section class="scene" style="height: 260vh">
  <div class="sticky" style="position: sticky; top: 0; height: 100vh; overflow: clip">
    <img class="visual" src="a.avif" />
    <div class="steps">
      <p data-step="0">Step one text</p>
      <p data-step="1">Step two text</p>
    </div>
  </div>
</section>
```
```js
const scene = document.querySelector(".scene");
const progress = () => {
  const r = scene.getBoundingClientRect();
  const total = r.height - innerHeight;
  return Math.min(1, Math.max(0, -r.top / total));
};
let raf = 0;
addEventListener("scroll", () => {
  if (raf) return;
  raf = requestAnimationFrame(() => {
    const p = progress();
    scene.style.setProperty("--p", p.toFixed(4));   // drive CSS: opacity, transform
    raf = 0;
  });
}, { passive: true });
```
- Put the animation math in CSS using `--p` where possible (`transform: scale(calc(1 + var(--p) * .15))`), with `will-change: transform` only on the animated element.
- Use `overflow: clip` on sticky containers (not `hidden` - it breaks sticky in some browsers? `overflow: clip` keeps sticky working).

## 3. Motion Rules for Scroll

- Linear mapping for progress, eased per-segment with `interpolate`/`clamp` in CSS `calc()` or JS.
- Only animate `transform` and `opacity`; never `top/left/width/height` or `box-shadow` during scroll.
- Text must be **readable in a still frame**: don't animate letters individually on scroll (illegible while moving). Animate blocks of 20-40 px + opacity.
- Scrub feel: add slight inertia only with a library (GSAP scrub 0.4-0.8); avoid jitter by clamping progress to 0-1.
- Scene transitions: crossfade 15-25% of the scene range, not a hard swap.

## 4. Progress and Navigation Affordances

- A thin progress bar (2-3 px) at top or a vertical dot nav on the right showing 4-6 scene dots.
- A "scroll" hint at the bottom of the hero (small animated chevron/line, disappears after 5-10% scroll).
- Skip link "Skip story" to jump past pinned sections for keyboard/screen-reader users.

## 5. Performance Budget

- 60 fps target: <= 1-2 animated elements at a time, each only transform/opacity.
- Avoid `position: fixed` + heavy blur on huge layers while scrolling (mobile GPUs choke). Blur <= 20 px only on small areas.
- Images: AVIF/WebP, `srcset`, `loading="lazy"` for below-the-fold scenes, `decoding="async"`.
- Video in scroll scenes: `muted playsinline preload="metadata"`; don't scrub a `<video>` on scroll on mobile (seek jank) - use image sequences or pre-rendered frames if scrubbing is required.
- Measure with Chrome Performance panel: no long tasks > 50 ms during scroll; CLS = 0.

## 6. Fallbacks and Accessibility

- `prefers-reduced-motion: reduce`: disable pinning, show all scene text stacked with static images (media query + JS check).
- No-JS: scenes must still show all text and images (render text without relying on JS to reveal it; progressively enhance).
- `IntersectionObserver` to pause animations when off-screen.
- Keyboard: the page must scroll normally (no scroll hijacking, no wheel listeners with preventDefault); anchor links work.

## 7. Anti-Patterns

- Scroll hijacking (preventDefault on wheel / custom virtual scroll) - breaks trackpads, keyboard, accessibility.
- Syncing text to scroll so fast it's unreadable (scroll 1 wheel notch = 300 px of timeline).
- Animating layout properties on scroll (jank).
- 12 scenes with no payoff.
- Hidden-by-default text that only appears via JS (blank page if JS fails).
- Scrubbing a 4K video on mobile.
- Pinning the whole page for 20 screens.
- No reduced-motion path.

## 8. QA Checklist

1. Storyboard table: 4-6 scenes, 100-160vh each, one idea per scene.
2. Sticky implementation with `position: sticky` + rAF progress (or CSS scroll-timeline with fallback).
3. Only transform/opacity animated; no layout properties; `will-change` limited.
4. Progress indicator + scroll hint; "skip story" link present.
5. Text readable in a paused frame (block-level animation, not per-letter).
6. Reduced-motion: static stacked content; no-JS: content visible.
7. Mobile 390px: 60fps scroll (Performance panel), no CLS, no video-scrub.
8. Images optimized; below-fold lazy.
9. Keyboard scroll works; no wheel hijacking.
10. Total height 6-10 screens; scroll reaches CTA in a reasonable number of swipes.
