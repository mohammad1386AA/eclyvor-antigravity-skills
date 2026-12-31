---
name: rtl-persian-web-polish
description: >-
  Designs, builds and QA-polishes right-to-left Persian (Farsi) websites, landing
  pages and web apps: Vazirmatn typography, CSS logical properties, mirrored
  layouts, bidi and mixed English/Persian text, Persian numerals and dates,
  forms, icons, mobile QA. Use when the brief is in Persian, when converting an
  LTR template to RTL, or when Persian text breaks alignment, direction, wrapping
  or readability.
---
> **Global Taste Rule:** Always enforce root [AGENTS.md](../../../AGENTS.md) — anti-AI-slop, asymmetric human pacing, organic texture, zero template clichés.

# RTL Persian Web Polish

Use this checklist alongside any visual design or frontend skill whenever the page is in Persian or has `dir="rtl"`.

## 1. Root direction and typography first

- Set `<html lang="fa" dir="rtl">`. Use `dir="ltr"` only on isolated Latin/code blocks, never on large layout wrappers as a hack.
- Font stack: `font-family: "Vazirmatn", "Segoe UI", Tahoma, system-ui, sans-serif;` — load weights 400, 500, 700, 800 (900 for display). Prefer **self-hosted `woff2`** with `font-display: swap`; Google Fonts can be slow or blocked from Iran, so always keep a local fallback (Tahoma).
- Persian body text: `line-height: 1.8–2.0`, `font-size: 16–18px`, `letter-spacing: 0` (never letter-space Persian — letters disconnect visually), no faux italic.
- Headlines: Vazirmatn 800/900, slightly tighter line-height (`1.3–1.4`), `text-wrap: balance`.
- Latin display/body pair when needed: `Space Grotesk` / `Inter`, applied only inside `[lang="en"], [dir="ltr"]` blocks.
- Never use `text-transform: uppercase` or wide-tracked all-caps eyebrows on Persian text; both are LTR-only treatments.

## 2. Logical CSS properties (no left/right)

Replace every physical property with its logical equivalent so the layout mirrors cleanly:

| Physical (avoid) | Logical (use) |
| --- | --- |
| `margin-left/right` | `margin-inline-start/end` |
| `padding-left/right` | `padding-inline-start/end` |
| `left/right` (positioning) | `inset-inline-start/end` |
| `text-align: left/right` | `text-align: start/end` |
| `border-left/right` | `border-inline-start/end` |
| `border-radius: 12px 0 0 12px` | `border-start-start-radius`, `border-start-end-radius`, `border-end-start-radius`, `border-end-end-radius` |
| `float: left/right` | `float: inline-start/inline-end` |
| `background-position: left 12px center` | pseudo-element positioned with `inset-inline-end` |

- Flexbox and grid follow `direction` automatically — keep DOM order logical and let the browser mirror it; do not use `order` or `row-reverse` hacks.
- Drawers, sidebars and slide-over menus enter from `inline-start` (the right side in RTL). For transforms use a direction-aware value (for example `transform: translateX(100%)` hidden on the inline-end side, `-100%` on the inline-start side) — verify visually in both directions.
- Avoid `100vw` widths (causes horizontal scroll); use `width: 100%` and `overflow-x: clip` on `html, body` as a safety net.

## 3. Mixed Persian + English (the #1 breakage)

Latin words, product names, URLs, code and numbers dropped inside a Persian sentence can reorder on phones (Android/iOS bidi). Fix at the HTML level:

- Wrap inline Latin, code, URLs, emails, phone numbers and dynamic Latin values in `<bdi>` or `<span dir="ltr" lang="en">…</span>`.
- For a long English line (slogan, command, code, URL) put it in its own block: `<p dir="ltr" lang="en" style="text-align: left">…</p>` — separate line/block, never inline inside a Persian sentence.
- For user-generated content add CSS `unicode-bidi: plaintext` so each paragraph takes the direction of its first strong character.
- Do not insert directional Unicode control characters (RLO/LRO/RLM) in templates — they break copy/paste and screen readers. Use markup and `<bdi>`.
- Test headings that contain `AI Studio 2026` or a brand name inside Persian; confirm the sentence reads right-to-left and the Latin token stays left-to-right in place.

## 4. Numbers, prices, dates and currency

- Be consistent: Persian digits with `Intl.NumberFormat('fa-IR')`, or Latin digits — pick one per product and keep it everywhere (prices, counters, tables).
- Dates: `Intl.DateTimeFormat('fa-IR', { calendar: 'persian', dateStyle: 'medium' })` for Jalali dates; never hardcode Gregorian month names inside a Persian UI.
- Tables/prices: `font-variant-numeric: tabular-nums`; keep price + unit together with `white-space: nowrap` on the token (`۱۲۵٬۰۰۰ تومان`).
- Long identifiers (IBAN, tracking codes, emails, @handles) are `<span dir="ltr" style="unicode-bidi: isolate">`.
- Match Persian punctuation: `،` (comma) and `؛` (semicolon) in Persian copy, not `,` `;`.

## 5. Component mirroring checklist

- **Navbar:** logo at inline-start (right), navigation flows right-to-left, primary CTA at inline-end (left); hamburger opens a drawer sliding from the right.
- **Icons:** flip only directional glyphs (back/forward chevrons, arrows, breadcrumb separators, undo/redo) with `transform: scaleX(-1)`. Never flip logos, clocks, checkmarks, play buttons, media controls or illustrated characters.
- **Carousels/sliders/tabs/progress/steps:** flow inline (start → end); for JS carousels (Swiper/Embla) set `dir="rtl"` on the container and verify drag direction, snap points and loop behavior on a real phone width.
- **Forms:** labels right-aligned (`text-align: start`); textareas/inputs `text-align: start`. Email, URL, password, OTP, phone and code inputs are `dir="ltr" text-align: left` inside, with `autocomplete` and correct `type`/`inputmode`.
- **Selects/dropdowns:** custom arrow via pseudo-element at `inset-inline-end`; when using native select, `background-position` must be mirrored.
- **Tables:** first column on the right; align text `start`; numeric columns `end`, `tabular-nums`.
- **Modal close buttons / back buttons:** top-inline-end / inline-start respectively.
- **Toggle/slider controls:** keep LTR semantics if the control is a numeric slider (min left, max right is conventional even in RTL), and label direction with text so it is unambiguous.

## 6. Persian editorial polish

- Write correct half-spaces (نیم‌فاصله / ZWNJ): «می‌شود», «نمی‌خواهم», «بسته‌ها» — never plain spaces or a Latin hyphen.
- Body measure: `max-inline-size: 62–70ch`; avoid long centered paragraphs — right-aligned (`text-align: start`) reads faster in Persian.
- Use `text-wrap: pretty` on paragraphs to avoid single-word last lines.
- Persian numerals inside Persian copy, Latin numerals inside code/data blocks.
- Keep `z-index` layers and focus rings visible; dark luxury palettes need at least 4.5:1 body-text contrast (gold `#E5B94C` on `#090A0E` is fine; check muted grays).
- Reserve space for Persian descenders/ascenders — tight `line-height` and fixed-height headings clip «ج» «چ» «پ» «ی».

## 7. Mandatory QA before delivery

1. Screenshot at **390×844** and **1440×900** (plus 768×1024 if the layout has a breakpoint there).
2. Assert `document.documentElement.scrollWidth <= window.innerWidth` at mobile width — no horizontal overflow.
3. Check on the screenshots:
   - navbar order, CTA side, drawer side, arrow/chevron directions;
   - no clipped Persian text or overlapping badges;
   - form alignment (Persian inputs right-aligned, email/URL inputs LTR);
   - prices, dates and mixed English sentences render in the right order;
   - focus-visible rings on every control, readable contrast.
4. Zero console errors and no broken fonts (confirm Vazirmatn actually loaded, fallback Tahoma acceptable).
5. Test one heading and one paragraph that mix Persian with a Latin product name — the most common real-world failure.
