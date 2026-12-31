---
name: teal-orange-cinema-grade
description: Builds the classic teal-and-orange cinematic grade properly (not a one-click LUT) - color-space setup, skin qualifier protection, shadow/highlight split-tone, contrast curve, saturation control and matching across shots. Use for trailers, films, brand films and talking-head channels.
---

# Teal-Orange Cinema Grade

Teal-orange works because it is **complementary contrast**: warm skin against cool shadows. Amateur versions saturate everything orange and turn the sky cyan. Pro versions protect the skin with a qualifier and keep the split subtle (10-25% teal in shadows, warm highlights).

## 1. Project Setup (do this first)

- Timeline color space: **DaVinci YRGB Color Managed** (Resolve) or Rec.709 gamma 2.4 (Premiere/AE with a LUT pipeline), working space Rec.709 or DaVinci Wide Gamut.
- Convert log input properly (S-Log3 -> Rec.709 or ARRI LogC -> Rec.709) with a camera LUT or Color Space Transform; **never apply a creative look LUT to log footage**.
- Set white balance and exposure per shot BEFORE the look (use a grey card / false color).

## 2. The Look, Step by Step (Resolve terms)

1. **Balance**: primaries wheels - neutralize white balance, expose the grey card to 45-50 IRE.
2. **Contrast**: S-curve in Curves; toe at 5-8 IRE (don't crush to 0); shoulder at 90-95 IRE with a soft roll-off.
3. **Split-tone (Log wheels)**:
   - Shadows: hue ~195-205° (teal), saturation 10-25%, level lifted subtly (gain ~0.0 to +0.05).
   - Highlights: hue ~35-42° (warm orange), saturation 8-18%.
   - Midtones: mostly neutral; a tiny warm push (+2-5%) keeps skin alive.
   - Keep the split **luma-masked** so the teal doesn't enter the skin midtones.
4. **Skin qualifier**: `Qualifier` -> skin range (hue 15-45°, sat 20-70%, luma 25-85%) with softness; `Window`/`Curve` on the Qualifier's saturation. Pull the teal out of skin (`Hue vs Hue` or `Hue vs Sat` on the key) and protect luminance.
5. **HSL secondaries**: 
   - Blues: hue toward 190-200°, sat -10 to -20% (sky/water stay natural, not neon).
   - Greens: hue -5 to +5, sat -15 to -25% (foliage control).
   - Oranges/yellows: sat +5 to +10% only on skin.
6. **Saturation**: global 0.9-1.05; use `Hue vs Sat` curve to keep skin around 45-55% sat (not 80%).
7. **Texture**: slight clarity -5 to -10 in skin, +5-15 on environment; grain 4-6% (optional); halation 20-40% on highlights.
8. **Vignette**: -0.2 to -0.35 stops; subtle.

## 3. Temperature Values (split-tone reference)

| Element | Target | Check |
| --- | --- | --- |
| Shadows (RGB balance) | B +4 to +8, G +2 to +4, R -2 | neutral gray reads slightly cool |
| Midtones | near neutral, R +0..+2 | skin warm |
| Highlights | R +3 to +6, B -2 to -4 | warm white |
| Skin | vectorscope on the skin line (≈ 25-35° hue), 50-65% vector length | not orange, not magenta |
| Sky | vectorscope blue at ~125-135° (not pushed to cyan) | 190-210° hue, sat <= 55% |

## 4. Matching Shots

- Keep a shot-by-shot `shot match` step BEFORE the look: align exposure, white balance, contrast using a greyscale chart or a consistent reference (e.g., a person's face across cuts).
- Apply the **same node tree / adjustment layer** to every shot (Resolve: copy-paste the grade nodes, then trim per shot).
- Compare shots side by side (Resolve: Lightbox/Cine mode, or export stills and put them in a 4-up grid).
- Check continuity on a contact sheet.

## 5. Conversions for Other Apps

- Create a grade LUT for Premiere/AE from Resolve: Right-click the clip in the Color page -> `Generate LUT` -> 33x33x33 `.cube`. Apply as a `Lumetri > Creative/Input LUT` at 80-100% (hide it when the source differs).
- In Premiere without Resolve: Lumetri `Creative` ("Teal Orange" presets are too strong - set intensity 30-50%), plus `Color Wheels` shadows toward teal, `Curves` for the S-curve, `HSL Secondary` for the skin.
- In AE: `Lumetri Color` (Teal/Orange wheels) or `Curves` + `Tint` + `Hue/Saturation` stack with a luma matte protecting the skin.

## 6. Anti-Patterns

- Look LUT applied directly to S-Log (washed-out contrast, clipped highlights) - convert first.
- Skin going orange/brown (qualifier missing or saturation pushed).
- Sky turning cyan-saturated (blue hue/sat not controlled).
- Teal in the midtones/shadows of the face (unmasked split-tone).
- Crushed blacks at 0 IRE (no room for the teal to live).
- Applying the same LUT to a shot with different white balance (all shots drift).
- Lifting blacks too high (0 sits at 10 IRE -> washed, milky).
- Over-vignetting (corners go black on mobile).

## 7. QA Checklist

1. Log/RAW converted to Rec.709 (or DaVinci Wide Gamut) BEFORE the look.
2. Grey card at 45-50 IRE; white not clipped; black >= 4-5 IRE.
3. Shadow split-tone hue ~200°, sat 10-25%, luma-masked out of skin.
4. Highlight split-tone hue ~38°, sat 8-18%.
5. Skin qualifier: vectorscope sits on the skin line, 50-65% vector length.
6. Blues 190-200° (not neon cyan); greens desaturated 15-25%.
7. Shot matching: 4-up contact sheet reads as one film.
8. Grain 4-6%, no banding in gradients (add dither/deband if needed).
