---
name: skin-tone-protection-vectorscope
description: Reads scopes (vectorscope, parade, waveform) and protects skin tones during grading - skin line reference, qualifier ranges, per-ethnicity tone targets, white balance checks and fixing common casts. Use whenever faces are in the frame and the grade moves colors.
---

# Skin Tone Protection & Vectorscope

Scopes don't lie. The vectorscope tells you **hue and saturation** of skin; the waveform/parade tells you **luma**. Protect the skin through the grade and you can push everything else hard.

## 1. Reading the Vectorscope

- **Skin line**: a line from the center toward ~**11 o'clock** (≈ 35-45° on the vectorscope's graticule for typical skin, roughly between the red and yellow targets, closer to red-orange for deeper skin).
- **Distance from center** = saturation. Typical healthy skin: vector length **50-70% of the skin-line target radius** (not touching the outer graticule).
- **Hue angle** = the skin's color: drifting toward yellow (clockwise) = too warm/greenish cast; toward red/magenta (counter-clockwise) = too pink/magenta.
- All skin in a shot should cluster in a **tight blob** along the line; a wide smear means mixed lighting.
- The vectorscope displays chroma only (no luma); use the waveform/parade for exposure.

## 2. Qualifier for Skin (Resolve HSL Qualifier)

| Parameter | Range | Notes |
| --- | --- | --- |
| Hue | 15°-45° | widen to 10-50 for redder/deeper skin |
| Saturation | 20%-70% | skin is mid-saturated |
| Luminance | 25%-85% | excludes dark shadows and blown highlights |
| Softness | 15-25 on hue, 20 on others | feather so no hard edges |
| Invert / mask | `Window` on the face or an `Highlight` on the qualifier to isolate cheeks | |

- After qualifying, view the **qualifier matte** (black/white) to check the face is fully selected and the background is not.
- Use the qualifier to: desaturate the grade's impact on skin (limit the teal), adjust the skin's hue/sat separately, or add a gentle skin-only curve.

## 3. Tone Targets by Skin Type

| Skin type | Hue position (angle) | What to watch |
| --- | --- | --- |
| Fair / light | slightly cooler on the line, lower sat (45-60% vector) | pink/magenta drift, blowout of highlights |
| Olive / Mediterranean | warm, slightly toward yellow | green cast from fluorescent light |
| Medium / tan | center of the line, 55-70% | orange oversaturation, green in shadows |
| Deep / dark | warm with red undertone, 55-75% (chroma reads lower) | crushed luma (raise shadows), grayness from desat |
| East Asian | slightly toward yellow, lower sat | yellow-green cast, over-brightening to "fix" exposure |

Rule: don't neutralize all skin to one hue; the *relative* consistency within a scene matters more. Never "brighten dark skin to match" - match the exposure of the face's midtone, not the skin tone.

## 4. Waveform / Parade Checks

- Face midtone: **45-65 IRE** for a well-lit key face; a backlit face can sit 30-40 IRE if intentional.
- Highlight roll-off on the forehead/cheek: <= 90-95 IRE, not clipped.
- Shadow side of the face: >= 15-20 IRE so it doesn't go muddy.
- RGB parade: skin's **R > G > B** in most cases (warm skin), with R-B difference not extreme; a green or blue bump on the face indicates a cast.
- Use a `False Color` LUT/overlay: skin at ~55-65% shows as the "correct" zone color (in Resolve false color ~pink/green band).

## 5. Fixing Common Casts

| Symptom | Scope tells you | Fix |
| --- | --- | --- |
| Face orange | vector beyond 70-80% on the skin line, hue toward red | `Hue vs Sat` reduce orange sat 10-20%; pull hue -3 to -5° |
| Face magenta/pink | hue counter-clockwise (toward red/magenta) | green +2 in the mids; reduce magenta sat |
| Face yellow-green (fluorescent) | hue clockwise; G bump in parade | `Tint` toward magenta (+5 to +10) in mids or a Green qualifier hue shift |
| Face blue (shade/daylight mixed) | B bump in parade; vector toward blue | warm temp in the qualifier only; correct WB before the look |
| Blown forehead | waveform clipping > 100 IRE | highlight recovery from log, or masks with -0.3 EV |
| Muddy/dark face | luma 20-30 IRE | lift face mids (+0.2 EV) with a soft window, not global exposure |
| Desaturated skin (teal grade) | vector length < 40% | raise skin sat via qualifier +10-15% before the look |

## 6. Workflow Order

1. Set white balance + exposure on the shot (skin looks "normal" before any look).
2. Open the vectorscope: confirm skin sits on the line at 50-70% length.
3. Save a power window around the face; qualify the skin; protect it while building the look.
4. After the look, re-check the vectorscope with the skin qualifier view ON (it should still be on the line).
5. Check 3 skin-tone frames across the project: the blob stays consistent.

## 7. Anti-Patterns

- Grading only by eye on an uncalibrated laptop display (the vectorscope is your ground truth).
- Applying a teal-orange LUT then "fixing" skin globally (breaks the environment) - use the qualifier instead.
- Wide qualifier softness picking up wood/sand in the skin selection.
- Over-saturating skin to "make it pop" (vector length > 80%).
- Brightening dark skin separately as a "fix" (changes skin identity; adjust exposure only).
- Judging skin on a phone screengrab with HDR tone-mapping (scopes on the actual file).
- Clipping the forehead to fix an under-exposed face.
- Forgetting the badge/logo colors also shift when a global hue/sat is pushed (check brand colors with the qualifier).

## 8. QA Checklist

1. Vectorscope: skin blob on the skin line (≈ 35-45°), 50-70% vector length.
2. Skins in multiple shots cluster consistently (compare a 4-up grid).
3. Parade: R > G > B on warm skin; no green/blue bump on the face.
4. Face midtone 45-65 IRE; highlight <= 90-95 IRE; shadow >= 15-20 IRE.
5. Qualifier matte: face selected, background excluded, softness 15-25.
6. Brand/product whites remain neutral (sat < 10) after the look.
7. False color check on one frame: skin sits in the target band.
8. Scope readings taken from the final encoded file (after compression).
