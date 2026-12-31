---
name: micro-interactions-button-states
description: Designs micro-interactions and complete button state systems - hover/active/focus/disabled/loading/success/error, press feedback timings, tactile easing, ripple avoidance and accessibility. Use when UI feels flat, cheap or unresponsive.
---

# Micro-Interactions & Button States

Micro-interactions are **feedback that keeps the user oriented**: did my press register, is it working, did it succeed? The rule is: fast (< 200 ms), subtle (1-3 px / 1.5-4% scale), and complete (every state designed).

## 1. Button State Matrix (design all 7)

| State | Visual change | Timing | Notes |
| --- | --- | --- | --- |
| Default | base fill/border/text | - | contrast >= 4.5:1 |
| Hover | brightness +4-8% or bg tint, 1-2 px lift | 120-180 ms ease-out | only `@media (hover:hover)` |
| Focus-visible | 2 px ring, offset 2-3 px, accent color | instant / 100 ms | never `outline: none` without a replacement |
| Active/pressed | scale 0.97-0.98, shadow reduced, brightness -3% | 60-90 ms | gives tactile feel |
| Disabled | opacity 0.45-0.55, cursor not-allowed, no hover | - | keep text readable (>= 3:1) |
| Loading | label -> spinner (same width!), disabled input | spinner 700-900 ms/rev | preserve width to avoid layout shift |
| Success / error | check icon / shake or red border + message | 200-300 ms | auto-revert success after 1.2-2 s |

```css
.btn {
  --btn-bg: #E5B94C; --btn-ink: #0B0B0D;
  display: inline-flex; align-items: center; justify-content: center; gap: .5rem;
  min-height: 48px; padding: 0 22px; border-radius: 12px;
  background: var(--btn-bg); color: var(--btn-ink); font-weight: 600;
  transition: transform .09s cubic-bezier(.2,.8,.2,1), background-color .16s ease, box-shadow .16s ease;
  touch-action: manipulation;
}
@media (hover: hover) { .btn:hover { filter: brightness(1.06); transform: translateY(-1px); } }
.btn:active { transform: scale(.97); transition-duration: .06s; }
.btn:focus-visible { outline: 2px solid #E5B94C; outline-offset: 3px; }
.btn[disabled], .btn[aria-disabled="true"] { opacity: .5; pointer-events: none; }
.btn[aria-busy="true"] { pointer-events: none; }
```

## 2. Timings & Easing Reference

| Interaction | Duration | Easing |
| --- | --- | --- |
| Hover color | 120-180 ms | ease-out |
| Press (down) | 50-90 ms | ease-out |
| Release/rebound | 120-180 ms | spring (damping 18-24) or ease-out |
| Checkmark draw | 250-350 ms | ease-out cubic |
| Toggle knob | 180-220 ms | cubic-bezier(.2,.8,.2,1) |
| Spinner cycle | 700-900 ms | linear |
| Tooltip show | 150-200 ms (delay 300 ms) | ease-out |
| Ripple (if used) | 400-500 ms | ease-out |

Anything above 300 ms feels sluggish for a button; only page-level/hero animations go to 600-800 ms.

## 3. Micro-interaction Cookbook

- **Magnetic button** (subtle): on hover, button translates 20-30% toward cursor, max 6-8 px; spring back on leave. Desktop only.
- **Icon nudge**: arrow icon translates +3 px X on hover (`translateX(3px)`), 180 ms.
- **Toggle**: knob slides + background crossfades; add a tiny squash (scaleX 1.08 at mid-travel, 120 ms) for tactility.
- **Checkbox**: box fills + check path draws (stroke-dashoffset, 200-260 ms) rather than a plain swap.
- **Input focus**: label floats up 85% size + border color to accent (180 ms); no layout jump.
- **Like/heart**: scale 1 -> 1.25 -> 1 over 300 ms with a few sparks (once, not looping).
- **Copy button**: text "Copy" -> icon check, 1.5 s revert.
- **Card hover**: lift 2-4 px + border brighten; image scale 1.03 inside `overflow:hidden`.
- **Success toast**: slide in from bottom 16 px + fade, auto-dismiss 3-4 s, with undo if destructive.

## 4. Loading & Async Feedback

- Spinner inside the button, label becomes "Saving..." or stays (keep width); `aria-busy="true"`.
- Disable double-submit on click (button lock) but keep the form accessible.
- Optimistic UI: show the new state immediately and reconcile (with revert + error toast on failure).
- Skeletons for content areas (see `loading-skeletons-perceived-speed`), not spinners, if the wait > 300 ms and shape is known.
- Minimum visible loading time 200-300 ms (avoid flash of spinner) and max ~10 s before a timeout message.

## 5. Error & Validation Micro-interactions

- Field error: border -> red `#E03B2F`, 1-2 px shake X (200 ms, 3 cycles max, amplitude 3-4 px), message appears below; never shake the whole page.
- Inline validation on blur (not on every keystroke); success shows a small check.
- Error message is text + `aria-live="polite"`; color alone is not enough.
- Respect reduced motion: shake -> simple fade/color change.

## 6. Accessibility Rules

- `@media (prefers-reduced-motion: reduce)`: remove transforms/springs, keep instant state changes (opacity/color ok).
- `:focus-visible` ring always present for keyboard users; `:focus:not(:focus-visible)` can suppress mouse ring.
- Pressed state via `aria-pressed`; busy via `aria-busy`; disabled via `disabled` attribute (not just CSS).
- Hit area >= 44x44 px even for icon buttons (use padding or pseudo-element).
- Touch devices need `:active` feedback (hover isn't available).
- Contrast in every state >= 4.5:1 (check hover/active backgrounds too).

## 7. Anti-Patterns

- No `:active` state (buttons feel dead on mobile).
- 400+ ms hover transitions (laggy feel).
- Bouncy overshoot on every button (cheap).
- Material ripple in a sleek minimal UI (style clash).
- Disabled buttons with unreadable 2:1 contrast.
- Spinner replacing the label and changing the button width (layout jump).
- Hover-only affordances (mobile users never see them).
- Animating `width/height/top/left` for press effects.
- `<div onClick>` buttons without keyboard/focus support.

## 8. QA Checklist

1. All 7 button states designed (default, hover, focus-visible, active, disabled, loading, success/error).
2. Hover 120-180 ms, press 50-90 ms, rebound spring/ease-out <= 180 ms.
3. Loading preserves the button width and sets `aria-busy`; no double submit.
4. Error/success feedback: text + `aria-live`, icon/shape in addition to color.
5. Focus-visible ring >= 2 px with offset; visible on all backgrounds.
6. `prefers-reduced-motion` disables transforms/springs.
7. Touch: `:active` state present; targets >= 44 px; `touch-action: manipulation`.
8. Hover styles wrapped in `@media (hover: hover)`.
9. Contrast >= 4.5:1 in each state.
10. Test with keyboard only and with a screen reader for one flow.
