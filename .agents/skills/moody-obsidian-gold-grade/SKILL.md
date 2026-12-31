---
name: moody-obsidian-gold-grade
description: Creates a dark, moody "obsidian + gold" luxury grade - deep neutral blacks, warm gold highlights, controlled skin, low saturation environment, soft highlight roll-off and subtle glow. Use for luxury brand films, watch/perfume ads, fashion and dark-theme promos.
---
> **Global Taste Rule:** Always enforce root [AGENTS.md](../../../AGENTS.md) — anti-AI-slop, asymmetric human pacing, organic texture, zero template clichés.

# Moody Obsidian-Gold Grade

The ECLYVOR house look: **near-black neutral shadows, warm gold highlights, everything else quiet**. It works because the palette is restricted: black, warm cream, one gold accent. Skin stays natural-warm, never orange; whites are warm but not yellow.

## 1. Tone Targets

| Region | Target | Notes |
| --- | --- | --- |
| Black point | 3-6 IRE (not 0) | keep gradation in the dark |
| Shadow lift | +1-3 IRE | subtle, cool-neutral |
| Lower midtones | 18-28 IRE | crush smoke/fabric slightly |
| Skin midtones | 45-65 IRE | keep the face the brightest midtone |
| Highlights | 80-92 IRE, soft shoulder | no clipped speculars except tiny glints |
| Saturation | global 0.85-0.95 | restrict palette |

## 2. Node/Step Order

1. **Balance** exposure + white balance (skin neutral first).
2. **Contrast**: keep the toe dark; an S-curve with a lowered black point (black offset -3 to -6) and a soft shoulder.
3. **Color palette**:
   - Shadows: tiny cool-neutral tint (B +2, R -1) or pure neutral - avoid teal here.
   - Highlights: warm gold `#E5B94C` direction: hue ~40-45°, sat 12-22% in the highlights.
   - Midtones: neutral, skin slightly warm.
4. **Saturation curve (Hue vs Sat)**: pull blues (-20%), greens (-25%), magenta (-15%); keep oranges/reds (skin) intact; tame yellow clarity on white fabric to avoid it turning cream-yellow.
5. **Qualifiers**: protect skin (hue 15-45°, sat 20-70%) and white product labels (luma > 80, sat < 10%) - keep them clean white/neutral.
6. **Glow**: highlight-only soft glow (threshold 80-85 IRE, blur 20-40 px, screen/add 10-25%) for a "lit" sheen; halation on glints 25-40%.
7. **Vignette**: -0.25 to -0.45 stops, wide feather.
8. **Texture**: grain 3-5%; slight clarity +5-10 on product, -5 on skin; sharpening 0.5.
9. **Dither/deband**: gradients in the dark background need dithering (`deband` or film grain).

## 3. Resolve Primaries/Lift Values (starting point)

- Lift: R -0.002, G 0.000, B +0.002 (neutral cool)
- Gamma: R +0.01, G 0.00, B -0.01 (warm mids)
- Gain: R +0.02, G +0.01, B -0.03 (warm highlights)
- Offset: -0.003 (deepen the black point)

Then refine with `Hue vs Sat` and the skin qualifier.

## 4. Lighting Principles (what makes the grade work)

- Single-source key with negative fill (black flags) -> dark background + one bright edge. The grade can't save flat white-light footage; suggest a re-shoot or heavy contrast shaping.
- Backgrounds: `#0B0B0D` (obsidian) with a subtle radial gradient; avoid pure `#000` (clips into banding).
- Gold accent in the scene (foil, light, text) matches the highlight tint `#E5B94C` / `#C8A24A`.
- Cream text `#F4EBDD` - never pure white (too harsh against obsidian).

## 5. Graphics to Match

| Element | Value |
| --- | --- |
| Text color | `#F4EBDD` / `#E5B94C` accent |
| Panels | `#0B0B0D` at 82-90% or glass 10-14% white |
| Lines/strokes | 1-1.5 px `#FFFFFF` at 18-25% or gold at 40-60% |
| Glow on text | very subtle: blur 6-10 px gold at 15-25% (not neon) |
| Gradients | linear `#111114 -> #060607`; add 2-3% noise |

## 6. Common Mistakes

- Crushing shadows to 0 -> no gradient, banding, "cheap dark filter".
- Highlight tint pushed too yellow (whites look dirty) - check white product labels.
- Skin going orange (saturation > 1.0 + warm highlights).
- Boosting contrast after the vignette (corners crush).
- Heavy black vignette + grain = muddy noise in the corners.
- Using blue-teal shadows AND gold highlights AND saturation (becomes a gamer montage).
- Applying glow to text (letters halo into a soft mush).
- Background `#000000` in graphics with 8% banding on streaming.

## 7. QA Checklist

1. Black point 3-6 IRE (not 0); shadows keep gradation.
2. Highlights warm gold (hue ~42°), whites not yellow (product label check).
3. Skin qualifier protected; vectorscope on the skin line.
4. Environment saturation 0.85-0.95; blues/greens pulled 15-25%.
5. Glow only on highlights (> 80 IRE), 10-25% opacity; text has no glow.
6. Vignette -0.25 to -0.45; check corners at 100%.
7. Grain 3-5% + dither on gradients; check banding on a dark wall/sky.
8. Still frame matches the brand palette (`#0B0B0D`, `#E5B94C`, `#F4EBDD`) side by side.
