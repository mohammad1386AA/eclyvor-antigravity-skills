---
name: ae-lower-thirds-broadcast
description: Designs broadcast-grade lower thirds and name supers in After Effects - layout grids, legibility rules, in/out animation, long-name handling, RTL/Persian variants and safe-area compliance. Use for interviews, event coverage, YouTube and news-style graphics.
---

# AE Lower Thirds (Broadcast)

A lower third has **0.4 seconds** to be read. Name + role, clean bar, one animation. Build a master template with 3 text fields and a controller, then output as MOGRT/AEP.

## 1. Layout Grid (16:9, 1920x1080)

| Element | Position | Size |
| --- | --- | --- |
| Name | x 120 px, baseline y 900-930 | 48-56 px bold |
| Role / title | x 120 px, y 950-980 | 26-32 px regular, 75-85% opacity |
| Accent bar | x 80-120 px, height = name+role block + 24 px | 6-8 px wide, brand color |
| Backing panel | from x 60 to text-width + 80 px, y 860-1000 | black 60-75% or brand gradient |
| Logo bug | top-right x 1720-1840, y 60-120 | 40-56 px, 80% opacity |
| Safe margin | 90% title-safe | keep all text inside x 96-1824, y 54-1026 |

For social 9:16: name at x 60, y 1380-1440 (but clear of platform UI: put it at y 1200-1260); role under; bar on the side.

## 2. Typography Rules

- Font: a neutral grotesque (Inter, Roboto, Helvetica Now) or a brand font; **one** family, two weights.
- Name: 48-56 px, weight 600-700, tracking -1 to 0.
- Role: 26-32 px, weight 400, tracking +10 to +20, uppercase optional.
- Max **2 lines** for the name, 1 line for role (truncate with ellipsis beyond ~42 characters).
- Contrast: text on the backing panel >= 4.5:1 (check: white on black 70% is ~7:1).
- Never put the name on a busy video frame without the backing panel.

## 3. Animation (fast and quiet)

| Stage | Duration | Motion |
| --- | --- | --- |
| In - bar | 0-6 frames | scaleY 0 -> 100 from the left or center (ease-out) |
| In - panel | 2-8 frames | x 0 -> 100% wipe or opacity 0 -> 100 |
| In - text | 6-14 frames | y +16 -> 0, opacity 0 -> 100, 1-2 frame stagger between name and role |
| Hold | 3.0-4.5s | static (no subtle wiggle) |
| Out | 8-10 frames | opacity 100 -> 0 + x -12 px (or panel wipe back) |

- Total in <= 14 frames (0.47s); out <= 10 frames.
- Use Ease Out cubic (70-85% influence) for ins; ease-in for outs.
- No bounce, no spin, no typewriter, no glitch.
- Hold time: 3-4.5s for one name; 2.5-3s minimum.

## 4. Long and Multi-line Names

- If the name exceeds the text box: auto-shrink font to min 40 px, then wrap to line 2.
- Two-line name: line-height 1.1; role moves down; entire block shifts up 20 px to stay in safe area.
- Persian names: Vazirmatn (or IRANSansX), RTL paragraph, 44-52 px (Persian reads smaller), line-height 1.3, and keep the bar on the **right** side.

## 5. RTL / Persian Variant

- Mirror the composition horizontally for RTL: bar at right (x = 1740-1800), text right-aligned with the text anchor at x 1780.
- Numbers and Latin terms inside Persian names: use Latin digits if the rest is Latin; keep "Dr." style titles consistent.
- Use ZWNJ in names like "محمّدعلی" where the client's spelling requires it; verify the shaping.

## 6. Building as a Template

1. Create 3 text layers: `Name`, `Role`, `Handle/Handle`.
2. Create a `CTRL` null with Sliders for `In`, `Hold`, `Out` and a Checkbox for `Progress bar`.
3. Parent or expression-link the animation to `time - inPoint` markers; use `Essential Graphics` to expose the text and colors.
4. Export as `.mogrt` (Premiere) and keep an `.aep` master with a per-series color preset.
5. Add 2-3 line breaks inside the text source for handoff instructions ("paste name here, max 42 chars").

## 7. Sound

- Optional soft tick/whoosh at the in-frame (0.1-0.2s, -18 dBFS); silence is also perfectly fine.
- Never let a lower-third SFX overlap a speech word; place it 2-3 frames before the speaker starts.

## 8. Anti-Patterns

- 1-second in animation before the text appears.
- Name covering the speaker's mouth / eyes in tight interviews (put the lower third on a slightly higher y band or crop the frame).
- Text on the bottom edge (cut by some TV safe areas).
- All caps for a long name (wide, harder to read).
- 3+ colors / gradient text with outline + shadow + glow.
- Hard cut-in/out (jarring on broadcast).
- A lower third that stays for 8-10s.
- Using a different font than the series template (breaks the broadcast look).

## 9. QA Checklist

1. All text inside title-safe (16:9: x 96-1824, y 54-1026).
2. Contrast >= 4.5:1 on the backing panel; no text on raw busy footage.
3. In <= 14 frames, out <= 10 frames, hold 3-4.5s.
4. One font family, two weights; sizes per spec.
5. Long-name and 2-line behavior tested.
6. Persian variant: RTL, right bar, shaping verified.
7. MOGRT export tested in Premiere; sample names swapped for real ones cleanly.
8. Name/role spelled exactly as provided by the client.
