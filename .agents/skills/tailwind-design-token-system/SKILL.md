---
name: tailwind-design-token-system
description: Sets up a Tailwind CSS design token system - CSS variables mapped to Tailwind theme, semantic color scales, spacing/type/radius/shadow tokens, dark mode, component classes with @layer, and avoiding arbitrary-value chaos. Use when starting or cleaning up a Tailwind project.
---

# Tailwind Design Token System

Tailwind's power is **constrained utility vocabulary**. Define tokens once (CSS variables + theme mapping), use semantic names (`bg-surface`, `text-muted`, `rounded-card`), and forbid arbitrary values except for one-off layout tweaks.

## 1. Token Architecture (three layers)

1. **Primitive**: raw values (color ramps, spacing numbers).
2. **Semantic**: role-based (`--color-bg`, `--color-surface`, `--color-ink`, `--color-muted`, `--color-line`, `--color-accent`).
3. **Component**: only when a component has complex states (`--btn-bg`, `--btn-bg-hover`).

```css
/* app.css (or globals.css) */
@import "tailwindcss";                 /* Tailwind v4 */
:root {
  --bg: #0B0B0D; --surface: #111114; --surface-2: #17171B;
  --ink: #F4EBDD; --muted: rgba(244,235,221,.62); --line: rgba(255,255,255,.10);
  --accent: #E5B94C; --accent-ink: #0B0B0D; --danger: #E03B2F; --success: #2E9E6B;
  --radius-card: 20px; --radius-pill: 999px;
  --shadow-card: 0 24px 64px rgba(0,0,0,.4);
  --font-display: "Cormorant Garamond", Georgia, serif;
  --font-sans: "Inter", system-ui, sans-serif;
  --step-1: clamp(1.2rem, 1.1rem + .5vw, 1.4rem); /* ... */
}
[data-theme="light"] {
  --bg: #F4F1EA; --surface: #FFFFFF; --surface-2: #EFEBE1;
  --ink: #111418; --muted: rgba(17,20,24,.64); --line: rgba(17,20,24,.12);
  --accent: #1F5C4A; --accent-ink: #FFFFFF;
}
@theme inline {                         /* Tailwind v4: expose tokens as utilities */
  --color-bg: var(--bg); --color-surface: var(--surface); --color-surface-2: var(--surface-2);
  --color-ink: var(--ink); --color-muted: var(--muted); --color-line: var(--line);
  --color-accent: var(--accent); --color-accent-ink: var(--accent-ink);
  --color-danger: var(--danger); --color-success: var(--success);
  --radius-card: var(--radius-card); --radius-pill: var(--radius-pill);
  --shadow-card: var(--shadow-card);
  --font-display: var(--font-display); --font-sans: var(--font-sans);
}
```
Tailwind v3 equivalent (`tailwind.config.js`):
```js
export default {
  darkMode: ["class", '[data-theme="dark"]'],
  theme: {
    extend: {
      colors: {
        bg: "var(--bg)", surface: "var(--surface)", "surface-2": "var(--surface-2)",
        ink: "var(--ink)", muted: "var(--muted)", line: "var(--line)",
        accent: { DEFAULT: "var(--accent)", ink: "var(--accent-ink)" },
      },
      borderRadius: { card: "var(--radius-card)", pill: "var(--radius-pill)" },
      boxShadow: { card: "var(--shadow-card)" },
      fontFamily: { display: ["var(--font-display)"], sans: ["var(--font-sans)"] },
    },
  },
};
```

## 2. Usage Rules

| Instead of | Use |
| --- | --- |
| `bg-[#0B0B0D]` | `bg-bg` |
| `text-[#F4EBDD]` / `text-white/60` | `text-ink` / `text-muted` |
| `border-white/10` | `border-line` |
| `rounded-[20px]` | `rounded-card` |
| `shadow-[0_24px_64px_rgba(0,0,0,.4)]` | `shadow-card` |
| `text-[17px]` | `text-base` / `text-step-1` |
| `p-[22px]` | `p-5` or `p-6` (4/8 scale) |

- Allowed arbitrary values only for unique layout math (e.g., `h-[calc(100svh-64px)]`) and one-off positioning; if a value repeats 3 times, make it a token.
- Spacing: default 4px scale (1 = 4px); use multiples 1,2,3,4,6,8,12,16,24 only.
- Max 2 shadows, 3 radii, 2 font families as tokens.
- Component variants via `cva`-style objects (or a small `cn` helper using clsx + tailwind-merge), not sprawling string interpolation.

## 3. Component Layer (escape hatch, use sparingly)

```css
@layer components {
  .btn { @apply inline-flex items-center justify-center min-h-12 px-5 rounded-pill font-semibold transition-transform duration-100 active:scale-[.97] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-accent; }
  .btn-primary { @apply bg-accent text-accent-ink hover:brightness-105; }
  .btn-ghost { @apply bg-transparent text-ink border border-line hover:bg-surface; }
  .card { @apply bg-surface rounded-card shadow-card border border-line p-6; }
}
```
- Keep utilities in JSX for layout; use `@layer components` for repeated multi-state patterns (buttons, inputs, cards).
- Don't create a `.title-1/.title-2` typography soup; encode type roles as tokens or component classes at most 6.

## 4. Dark/Light Mode

- Token switching via `[data-theme]` on `<html>`; `color-scheme` property set to match (`color-scheme: dark` / `light`).
- Prefer CSS variables (no `dark:` duplication everywhere). `dark:` utilities only for one-off adjustments.
- Test contrast in both themes; images with transparency may need a dark/light variant.
- Store preference in `localStorage` + `prefers-color-scheme` default; avoid a flash (inline script in `<head>` sets `data-theme` before paint).

## 5. Type Scale in Tailwind v4

```css
@theme {
  --text-xs: .75rem; --text-sm: .875rem; --text-base: 1rem;
  --text-step-1: var(--step-1); --text-step-2: var(--step-2);
  --text-step-3: var(--step-3); --text-step-4: var(--step-4);
  --text-step-5: var(--step-5); --text-step-6: var(--step-6);
}
```
- Pair each step with a line-height in the theme if possible; use `leading-*` overrides for display.

## 6. Cleanup Checklist for Existing Projects

1. `rg "\[#" src` -> list arbitrary hex values; map each to a token.
2. Count distinct `rounded-[...]`, `shadow-[...]`, `text-[...px]` - consolidate.
3. Find duplicate button/card class strings (>= 5 occurrences) -> extract a component class or variant.
4. Replace `text-white/60`-style ad hoc opacity with `text-muted`.
5. Check dark mode contrast and the `dark:` count (should be low).
6. Add a `cn()` helper: `clsx` + `tailwind-merge` to avoid class conflicts.

## 7. Anti-Patterns

- Arbitrary hex values everywhere (`bg-[#0B0B0D]` in 40 files).
- A 10-shade custom palette where 3 semantic colors would do.
- Dark mode implemented with `dark:` duplicated for every element.
- `@apply` for layout one-offs (defeats Tailwind and bloats CSS).
- Mixing px and the spacing scale.
- No `cn()` helper -> conflicting classes (`p-4` + `p-6` both applied, last wins unpredictably).
- Tokens defined only in `tailwind.config` as static hex (no CSS variables) -> can't switch themes at runtime.
- Font loaded 5 weights without tokens.

## 8. QA Checklist

1. `:root` semantic tokens (bg, surface, surface-2, ink, muted, line, accent, danger, success).
2. `@theme inline` (v4) / `theme.extend` (v3) maps every token to utilities (`bg-surface`, `text-muted`, etc.).
3. Arbitrary value grep: only layout-math exceptions remain.
4. Spacing on the 4px scale; radii/shadows/fonts <= token list.
5. Component classes for button/card/input via `@layer components`; variants via cva/cn.
6. Dark/light via `[data-theme]` tokens + inline no-flash script; `color-scheme` set.
7. Contrast checked in both themes (4.5:1 body).
8. Type steps defined as tokens and used (no ad hoc `text-[17px]`).
9. `cn()` (clsx + tailwind-merge) used for conditional classes.
10. `npx tailwindcss --help`/build output CSS size reasonable (< 50 KB gzip vs headlessui + custom).
