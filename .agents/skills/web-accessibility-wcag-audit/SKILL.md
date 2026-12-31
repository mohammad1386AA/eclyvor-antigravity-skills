---
name: web-accessibility-wcag-audit
description: Audits and fixes web accessibility against WCAG 2.2 AA - contrast ratios, keyboard/focus, semantics/landmarks, forms, images/alt, motion, ARIA pitfalls, screen-reader checks and a manual+automated testing checklist. Use before shipping or when an audit is requested.
---

# Web Accessibility (WCAG 2.2 AA) Audit

Accessibility is **structure + contrast + keyboard + labels**. Automated tools catch ~30-40% of issues; the rest is manual keyboard and screen-reader testing. Fix in this order: semantics, keyboard/focus, contrast, forms, motion.

## 1. Contrast (1.4.3 / 1.4.11)

| Text type | Minimum ratio |
| --- | --- |
| Body text (< 24 px regular / < 18.66 px bold) | **4.5:1** |
| Large text (>= 24 px regular or >= 18.66 px bold) | 3:1 |
| UI components + graphical objects (icons, borders, focus rings) | 3:1 |
| Placeholder text | 4.5:1 (it's text) |
| Disabled controls | exempt but keep readable |

- Check muted text (`opacity: .6` on dark) carefully - it often drops below 4.5:1.
- Don't rely on color alone (1.4.1): links in body text need underline or >= 3:1 against surrounding text + a non-color cue; form errors need text + icon; status needs text.
- Tools: browser DevTools contrast picker, axe DevTools, Stark, WebAIM Contrast Checker.

## 2. Semantics and Landmarks

- One `<h1>` per page; headings in order (no skipping h2 -> h4 for style). Headings describe sections - not just font sizes.
- Landmarks: `<header>`, `<nav>`, `<main>`, `<footer>`, `<aside>`; `<section>` with an accessible name (`aria-labelledby`).
- Buttons are `<button>`, links are `<a href>` - never a `<div onClick>` as a control. A link navigates; a button acts.
- Lists: `<ul>/<ol>` for list content; tables with `<th scope>` and `<caption>`; forms with `<label for>`.
- Language: `<html lang="fa" dir="rtl">` (or `lang="en"`); mark language switches inline `<span lang="en">`.
- Skip link: first focusable element "Skip to content" -> `#main`.

## 3. Keyboard and Focus (2.1.1 / 2.4.7 / 2.4.11)

- Every interactive element reachable by Tab, operable by Enter/Space/Arrows as expected.
- Visible focus ring: `:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }` - never remove outlines without a replacement.
- Logical tab order follows visual order; avoid positive `tabindex`.
- No keyboard traps (modals/drawers: trap focus inside while open, Esc closes, focus returns to trigger).
- Sticky headers/footers: focused element must not be hidden behind sticky bars (scroll-margin / scroll-padding: `scroll-padding-top: 80px`).
- Focus not obscured (2.4.11 AA in 2.2): when focus moves, the element is fully visible.
- Skip links and landmarks let keyboard users bypass nav.
- Custom widgets (tabs, accordions, comboboxes, menus, dialogs) need ARIA roles + keyboard patterns (WAI-ARIA Authoring Practices) or use native elements/platform `<dialog>`.

## 4. Forms

- Every input has a visible `<label for="id">` (placeholder is not a label).
- `autocomplete` attributes (name, email, tel, address) - 1.3.5.
- Errors: linked via `aria-describedby`, announced (`role="alert"` or `aria-live`), describe how to fix (3.3.1/3.3.3).
- Required marked in text (not only color/asterisk without explanation); optional marked if most fields are required.
- Group related inputs with `<fieldset>` + `<legend>` (radios, checkboxes, address).
- Don't block paste in password/confirm fields (3.3.8 accessible authentication in 2.2).
- Target size (2.5.8 AA): 24x24 CSS px minimum (we recommend 44x44 for touch).
- No time limit without a way to extend, or 20s+ timeout warning.

## 5. Images, Media, Motion

- `<img alt="...">` meaningful description; decorative `alt=""`; icon-only buttons get `aria-label`.
- Complex images (charts) need a text alternative/summary (long description link).
- Video: captions (prerecorded audio), transcript, audio description for visual-only info; `<track kind="captions">`.
- Autoplay video: muted, <= 5 s or a pause control; no auto-playing audio.
- Animation: `prefers-reduced-motion` respected; no flashing > 3 times/second (seizure - 2.3.1); parallax/scroll animations can be disabled.
- Content reflows at 320 px width / 400% zoom without two-dimensional scrolling (1.4.10) - except data tables/maps.

## 6. ARIA Pitfalls

- First rule of ARIA: don't use ARIA if a native element works.
- `aria-label` on a `<div>` without a role does nothing.
- Don't add `role="button"` without tabindex + key handlers.
- `aria-hidden="true"` must not contain focusable elements (focusable hidden = broken).
- `aria-expanded`, `aria-controls`, `aria-selected`, `aria-current` need to stay in sync with the state.
- Live regions: `aria-live="polite"` for status, `assertive`/`role="alert"` only for errors; region must exist in DOM before content changes.
- Decorative SVGs: `aria-hidden="true" focusable="false"`; meaningful SVGs: `role="img"` + `<title>`.

## 7. Testing Procedure

1. Automated: axe DevTools / Lighthouse a11y (fix all critical/serious); HTML validator.
2. Keyboard only: unplug the mouse, tab the whole page, operate all controls, check focus visibility and traps.
3. Zoom/reflow: 200% browser zoom, 400% (320 px equivalent), Windows high contrast.
4. Screen reader smoke test: NVDA (Windows) or VoiceOver (macOS/iOS) - headings list, landmarks, form labels, error announcement.
5. Contrast: sample all text colors on their real backgrounds (including glass/hover states).
6. Motion: OS "reduce motion" on, check animations stop.
7. Mobile: TalkBack/VoiceOver swipe navigation; tap target sizes.

## 8. Anti-Patterns

- `outline: none` globally (no focus indicator anywhere).
- Placeholder-only inputs; error messages only in red.
- Clickable `<div>`/`<span>` without role/keyboard.
- Icon-only buttons with no accessible name.
- Modal without focus trap or Esc close.
- `aria-hidden="true"` on a wrapper containing the focused button.
- Carousel that auto-advances < 5 s without pause.
- Disabled buttons with 2:1 contrast and no explanation.
- Motion that ignores `prefers-reduced-motion`.
- Tiny 16-20 px tap targets.

## 9. QA Checklist

1. Contrast: body 4.5:1, large 3:1, UI parts 3:1, placeholders 4.5:1.
2. One h1, ordered headings, landmarks, `<html lang dir>` correct, inline language spans.
3. Skip link present; buttons vs links semantically correct.
4. Tab order logical; focus-visible ring on everything; no traps; sticky bars don't hide focus.
5. Modals: `role="dialog"`/`<dialog>`, aria-modal, focus trap, Esc, return focus.
6. Forms: labels, autocomplete, error text linked via aria-describedby/alert, fieldset/legend for groups, no paste blocking.
7. Images alt correct; icon buttons labelled; video captions/transcript present.
8. Reduced motion respected; no > 3 flashes/s; autoplay muted with pause control.
9. Reflows at 320 px / 400% zoom (no horizontal scroll except tables).
10. axe/Lighthouse = 0 critical/serious; keyboard + screen-reader smoke test passed.
