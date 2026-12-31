---
name: framer-motion-page-transitions
description: Implements smooth page transitions and shared-element transitions in React with Framer Motion / Motion - AnimatePresence, layoutId, route-level transitions in Next.js App Router, scroll restoration, and performance/accessibility rules. Use for SPAs, marketing sites and app shells.
---

# Framer Motion Page Transitions

Page transitions are **enter/exit + shared elements + timing** - and a fight with the router. Keep a single `<AnimatePresence>` at the layout level, use `layoutId` for shared elements, and never block navigation for more than ~300-400 ms.

## 1. Basic Pattern (React Router / SPA)

```tsx
import { AnimatePresence, motion } from "framer-motion";
import { useLocation, Routes, Route } from "react-router-dom";

const pageVariants = {
  initial: { opacity: 0, y: 16 },
  animate: { opacity: 1, y: 0, transition: { duration: 0.35, ease: [0.16, 1, 0.3, 1] } },
  exit: { opacity: 0, y: -8, transition: { duration: 0.2, ease: "easeIn" } },
};

<div className="page">
  <AnimatePresence mode="wait" initial={false}>
    <Routes location={location} key={location.pathname}>
      <Route path="/" element={<motion.div variants={pageVariants} initial="initial" animate="animate" exit="exit"><Home/></motion.div>} />
      ...
    </Routes>
  </AnimatePresence>
</div>
```
- `mode="wait"`: exit finishes before enter (clean, slower); `mode="popLayout"` lets them overlap (snappier); `mode="sync"` default may overlap awkwardly.
- Key the route by `location.pathname` (plus search if needed) so AnimatePresence sees a new child.
- Durations: exit 150-220 ms, enter 300-400 ms. Total perception <= 500 ms.

## 2. Next.js App Router

- Client wrapper component at the layout level:
```tsx
"use client";
import { AnimatePresence, motion } from "framer-motion";
import { usePathname } from "next/navigation";
export function PageTransition({ children }: { children: React.ReactNode }) {
  const pathname = usePathname();
  return (
    <AnimatePresence mode="wait" initial={false}>
      <motion.div key={pathname}
        initial={{ opacity: 0, y: 12 }} animate={{ opacity: 1, y: 0 }} exit={{ opacity: 0 }}
        transition={{ duration: 0.3, ease: [0.16, 1, 0.3, 1] }}>
        {children}
      </motion.div>
    </AnimatePresence>
  );
}
```
- Caveats: App Router streams; exit animations for server components can be flickery. For critical UX, consider View Transitions API (`experimental.viewTransition` in Next 15) or simple CSS `@starting-style` fades.
- `usePathname` in a layout doesn't re-render on every navigation for intercepted/parallel routes - test.
- Restore scroll: `"use client"` + `useEffect(() => window.scrollTo(0,0), [pathname])` or `<ScrollRestoration/>` from the router; scroll restoration fights fixed transitions if the old page scrolls during exit.

## 3. Shared Element Transitions (`layoutId`)

```tsx
// list item
<motion.article layoutId={`card-${id}`} onClick={() => navigate(`/case/${id}`)}>...</motion.article>
// detail page header
<motion.div layoutId={`card-${id}`} className="detail-hero">...</motion.div>
```
- Both elements must be mounted simultaneously during the transition (AnimatePresence overlap mode or the layout stays mounted).
- Keep the shared element simple (image, title) - morphing entire cards is janky.
- `layout` prop animates any layout change; `layout="position"` when only position changes (cheaper).
- Use `LayoutGroup` to scope shared layouts and `layoutId` namespace by route.
- Images: same aspect ratio or `object-fit: cover`; different ratios cause distortion unless you use a container with `layout` and `overflow: hidden`.

## 4. Variants and Staggering

```tsx
const container = { animate: { transition: { staggerChildren: 0.06, delayChildren: 0.05 } } };
const item = { initial: { opacity: 0, y: 20 }, animate: { opacity: 1, y: 0, transition: { duration: 0.45, ease: [0.16,1,0.3,1] } } };
<motion.ul variants={container} initial="initial" animate="animate">
  {items.map(i => <motion.li key={i} variants={item}>{i}</motion.li>)}
</motion.ul>
```
- Parent variants propagate to children; children must not have their own `initial`/`animate` props.
- Match the route transition's enter time so the page content stagger doesn't start before the page is on screen.

## 5. Accessibility and Reduced Motion

```tsx
import { MotionConfig, useReducedMotion } from "framer-motion";
<MotionConfig reducedMotion="user"> ... </MotionConfig>   // disables transform/opacity animations for users who asked
```
- `useReducedMotion()` to swap to a crossfade only or no animation.
- Focus management on route change: move focus to the `<main>` (tabIndex -1) or the new `<h1>`; announce route change (Next's router handles scroll but not focus).
- Don't animate the whole page with `filter: blur` (expensive + motion sickness).

## 6. Performance Rules

- Animate `transform` and `opacity` only; avoid animating `height`, `width`, `top` (layout).
- `layout` animations can be costly on big lists - use `layout="position"` and limit to small groups.
- `will-change` is managed by Framer Motion; don't add it manually everywhere.
- Lazy-load heavy pages with `React.lazy` + Suspense so the enter animation doesn't play on an empty white screen.
- Images inside animated cards: `priority` on hero, dimensions set (CLS).

## 7. Anti-Patterns

- AnimatePresence without stable `key` (exit never fires or fires for the wrong page).
- 1-second exit animations (users feel stuck; navigation feels broken).
- Animating `filter: blur(20px)` on the full page.
- Shared `layoutId` across list items without unique ids (cards fly across the screen).
- Forgetting `reducedMotion="user"`.
- Scroll restoration running during exit animations (the page jumps to top while fading).
- Re-mounting layout-level AnimatePresence inside a scrolling child.
- Using page transitions to hide slow data fetching (the transition ends in a spinner).

## 8. QA Checklist

1. One `AnimatePresence` at the layout level; key = pathname.
2. Exit 150-220 ms, enter 300-400 ms; total <= 500 ms.
3. `mode="wait"` or careful overlap; no double scrollbars/jumps.
4. Scroll restored to top on navigation (after exit or via router).
5. Shared elements: unique `layoutId`, both mounted during transition, matching ratio.
6. Focus moved to main/h1 on route change; route announced.
7. `MotionConfig reducedMotion="user"` + `useReducedMotion` fallback.
8. Only transform/opacity animated; no full-page blur.
9. No white flash: page content rendered before enter animation.
10. Back/forward navigation animations look correct (direction-aware if implemented).
