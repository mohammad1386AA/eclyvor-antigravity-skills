---
name: responsive-mobile-first-polish
description: Polishes responsive layouts mobile-first - breakpoint strategy, fluid type/space with clamp, touch targets, viewport/safe-area handling, iOS quirks (100vh, input zoom), image behavior and a final device QA checklist. Use before shipping any marketing page or web app.
---

# Responsive Mobile-First Polish

Write the CSS for 360-390 px first, then layer enhancements at larger breakpoints. The common failure is a "responsive" site that's technically reflowing but feels cramped, has tiny taps, or breaks on iOS.

## 1. Breakpoint Strategy

| Name | Min width | Layout |
| --- | --- | --- |
| base | 0 | 1 column, 16-20 px page margin |
| sm | 480 px | 2-col cards / small grids |
| md | 768 px | tablet: 2-col layout, larger type |
| lg | 1024 px | desktop nav, multi-column, 24-32 px gutter |
| xl | 1280 px | container 1200-1280 px, bigger display type |

- Mobile-first: base styles = mobile; use `@media (min-width: ...)` upward only.
- Content-driven breakpoints are fine too (container queries: `@container (min-width: 520px)`).
- Fluid values reduce breakpoint needs: `font-size: clamp(1rem, 0.9rem + 0.5vw, 1.25rem)`, `padding-inline: clamp(20px, 5vw, 72px)`.
- Container max-width 1200-1360 px with `margin-inline: auto; padding-inline: clamp(20px, 5vw, 72px)`.

## 2. Viewport & Safe Areas (iOS/Android)

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
```
```css
:root { --safe-top: env(safe-area-inset-top, 0px); --safe-bottom: env(safe-area-inset-bottom, 0px); }
.hero { min-height: 100svh; }          /* small viewport height; avoids 100vh jump */
.fixed-cta { bottom: calc(16px + var(--safe-bottom)); }
.nav { padding-top: var(--safe-top); }
```
- `100dvh` (dynamic) only where the element should resize with browser chrome; `100svh` for a stable hero; never raw `100vh` on mobile.
- Account for the iOS home indicator (34 px) and notch (with `viewport-fit=cover`).
- Horizontal scrolling containers: `overflow-x: auto; overscroll-behavior-x: contain; scroll-snap-type: x mandatory`.

## 3. Touch Targets & Interactions

- Tap targets >= 44x44 px (iOS) / 48x48 dp (Android); space between adjacent targets >= 8 px.
- Buttons: min-height 44-48 px, padding 12-16 px 20-24 px; `touch-action: manipulation` to remove 300 ms delay.
- Hover styles wrapped in `@media (hover: hover)`; provide `:active` feedback for touch (`transform: scale(.98)` or background dim).
- No hover-only content (tooltips/menus) - require tap/click.
- Sticky bottom CTA: add `padding-bottom: calc(88px + env(safe-area-inset-bottom))` to the page footer so it's never covered.
- Forms: inputs 16 px font minimum (prevents iOS zoom on focus), `type="email"/"tel"/"number"` for the correct keyboard, `autocomplete` attributes.
- Selects and date inputs on iOS: use native or a custom sheet; `-webkit-appearance: none` plus a custom chevron.

## 4. Typography & Images on Mobile

- Base font 16 px; body line-height 1.5-1.65; H1 `clamp(2rem, 7vw, 4.5rem)`.
- Avoid long unbreakable words overflowing: `overflow-wrap: anywhere` on headings; `hyphens: auto` with `lang`.
- Images: `img { max-width: 100%; height: auto; display: block; }` + `width/height` attrs + `aspect-ratio` to prevent CLS.
- Art direction with `<picture>`: portrait crop on mobile, landscape on desktop (`media="(min-width: 768px)"`).
- Full-bleed images: `width: 100vw; margin-inline: calc(50% - 50vw)` inside a padded container.
- Tables: wrap in `overflow-x: auto` or switch to card rows under 640 px.
- Code blocks: `overflow-x: auto; white-space: pre; -webkit-overflow-scrolling: touch`.

## 5. Navigation on Mobile

- Header: logo + one menu button (44 px); drawer full-screen with large links (>= 20 px, 56 px row height), close button top-right in reach.
- Body scroll locked while the drawer is open (`overflow: hidden` on html/body), and restore scroll position on close.
- Focus trap inside the drawer; Esc closes; focus returns to the menu button.
- Sticky header height <= 56-64 px; on scroll down, hide, on scroll up, show (optional, with small threshold).
- Bottom nav (if app-like): 3-5 items, 56-64 px height + safe-bottom padding.

## 6. Common iOS/Android Bugs

| Bug | Fix |
| --- | --- |
| 100vh content hidden behind Safari toolbar | use `100svh`/`100dvh` |
| Input focus zooms the page | input font-size >= 16 px |
| Rubber-band scroll reveals white bg | `html { background: var(--bg); }` |
| Sticky element jitters under `overflow-x: hidden` | use `overflow-x: clip` on the wrapper |
| Tap highlight flash on buttons | `-webkit-tap-highlight-color: transparent` + `:active` style |
| 300 ms tap delay | `touch-action: manipulation` on buttons/links |
| Fixed background-image scroll jank on iOS | avoid `background-attachment: fixed`; use a fixed-position pseudo-element or just scroll |
| 1px border disappears on high-DPI | use box-shadow 0 0 0 1px or borders >= 1px with transform-less layout |
| Landscape phone breaks hero | test 844x390; reduce hero min-height, clamp font sizes |

## 7. QA Matrix

Test at minimum: 360x640 (Android small), 390x844 (iPhone 14), 430x932 (iPhone Pro Max), 768x1024 (iPad portrait), 1024x768 (iPad landscape), 1440x900 (laptop), 1920x1080 (desktop). Also test with the browser at 200% zoom (reflow) and with OS font scaling.

## 8. Anti-Patterns

- Desktop-only hover menus on mobile (menu inaccessible).
- Tiny 10-12 px text or 28 px tap targets.
- Horizontal overflow (`document.documentElement.scrollWidth > innerWidth`).
- `position: fixed` hero with a 4K background image (jank).
- Tables squeezed into 360 px.
- `meta viewport` with `maximum-scale=1` or `user-scalable=no` (breaks accessibility).
- Fixed bottom CTA covering the footer/legal text.
- `100vh` sections on mobile Safari.

## 9. QA Checklist

1. Base styles are mobile-first; breakpoints at 480/768/1024/1280 only upward.
2. `viewport-fit=cover`; `svh`/`dvh` used; no raw `100vh` on mobile.
3. No horizontal scroll at 360, 390, 768, 1440 (`scrollWidth <= innerWidth`).
4. Tap targets >= 44 px; spacing >= 8 px; hover-only interactions removed.
5. Inputs 16 px+; correct `type`/`autocomplete`; labels present.
6. Images responsive with dimensions/aspect-ratio; `<picture>` art direction where needed.
7. Mobile nav: 44 px button, full-screen drawer, focus trap, scroll lock, Esc close.
8. Sticky bottom CTA has safe-area padding; footer not covered.
9. `overflow-x: clip` (not hidden) on wrapper; no iOS sticky jitter.
10. Tested at 200% browser zoom; text reflows without clipping.
11. Screenshots at 360, 390, 768, 1440 saved with the PR.
