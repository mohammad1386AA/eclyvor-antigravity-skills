---
name: film-halation-grain-emulation
description: Adds organic film halation, grain, gate weave and bloom to digital footage - Resolve/Premiere/After Effects recipes with exact thresholds, blur radii and blend modes, per-resolution grain sizing, and FFmpeg approximations. Use to de-digitalize clean footage.
---

# Film Halation, Grain & Organic Texture

Film character = **halation (red-orange glow on highlights) + grain (luma-weighted, not uniform) + slight softness**. The goal is to make digital look *photographed*, not to add a "vintage" filter. Subtle is the craft: if a viewer notices the effect, it's too much.

## 1. Halation (highlight bloom)

How it works physically: light hits the film base, reflects off the backing, re-exposes the emulsion around bright areas (a reddish halo).

| Parameter | Resolve (Color page) | After Effects | Premiere (Lumetri / native) |
| --- | --- | --- | --- |
| Threshold | Highlight qualifier: Y > 75-85 IRE | Extract highlights: `Levels` input white 200 -> output 255, black 150 -> 0 (or `Luma Matte`) | Lumetri > Effects > Bloom threshold ~80 |
| Blur | Gaussian 12-30 px at 1080p (scale with res: 2160p -> x2) | `Gaussian Blur` 14-34 px | `Gaussian Blur` on duplicated layer |
| Color | Red-orange tint `#FF5A2A` at 60-100% saturation | `Tint`/`Fill` `#FF6A3A` | `Tint` effect |
| Blend | Screen or Add at 35-65% opacity | `Screen` 30-50% | `Screen` 35-55% |
| Extra | Blur the *bright* areas only | Mask the highlight layer with a luma matte | - |

Steps (AE, most controllable):
1. Duplicate the footage; name it `HALATION`.
2. Add `Effect > Color Correction > Extract` or `Levels`: input black 160-190, input white 235-255 -> output black 0.
3. Blur with `Gaussian Blur` radius **16-30 px** (1080p), repeat edge pixels ON.
4. Tint toward red-orange: `Fill #FF6A3A` or `Tint` map whites to `#FF7A45`, blacks to `#000000`.
5. Set blend `Screen`, opacity **35-55%**; reduce to 20-30% on skin areas (mask by skin qualifier) so faces don't glow pink.
6. Optional: a second, wider, dimmer copy (blur 60-90 px, opacity 15%) for anamorphic bloom feel.

FFmpeg approximation:
```bash
ffmpeg -i in.mp4 -filter_complex \
"[0:v]split[a][b];\
 [b]lutrgb=r='if(gt(val,190),val,0)':g='if(gt(val,190),val*0.7,0)':b='if(gt(val,190),val*0.5,0)',gblur=sigma=18[hal];\
 [a][hal]blend=all_mode=screen:all_opacity=0.4" -c:v libx264 -crf 17 out.mp4
```

## 2. Grain (luma-weighted, sized to resolution)

- Grain size should stay **constant in real pixels** (film grain at 4K is the same physical size; scale in pixels not %): ~1.2-1.8 px at 1080p, ~2-3 px at 4K. In Resolve: `Grain` OFX with Size 0.6-0.9, Strength 0.25-0.5.
- Luma-weighted: more grain in midtones/shadows, less in highlights. AE: a `Fractal Noise` (scale 60-100, contrast 80, multilpy blend at 5-10%) masked by the inverted luma; or Resolve's Grain which is already luma-weighted.
- 35mm emulation: finer grain (lower size), 16mm: coarser grain with more texture.
- Strength: **4-8% opacity** of a soft-light/overlay noise layer at 1080p. Over 12% looks like noise, not grain.
- Add after all sharpening and after scaling to the delivery resolution.

FFmpeg grain:
```bash
ffmpeg -i in.mp4 -vf "noise=alls=8:allf=t+u,format=yuv420p" -c:v libx264 -crf 17 out.mp4   # subtle temporal grain
```
(`noise` is uniform; for luma-weighted, overlay a noise PNG with `Soft Light` in the NLE instead.)

## 3. Gate Weave and Softness (very subtle)

- Gate weave: 0.3-0.8 px position jitter + 0.05-0.1° rotation on a duplicate layer, or a `wiggle(8, 0.6)` position expression (AE) - only if the footage is locked-off/static.
- Softness: slight `Gaussian Blur` 0.3-0.6 px before the grain, plus a soft highlight roll-off (highlight compression via a top-anchored curve point).
- Chromatic aberration at the edges: 1-2 px red/blue offset on the outer 20% of the frame, masked radially - only for "old lens" looks.

## 4. When to Use Which

| Source | Halation | Grain | Softness |
| --- | --- | --- | --- |
| Clean digital, well-lit | 35-50% | 5-8% | 0.3 px |
| Log/flat finance footage after grade | 25-40% | 4-6% | optional |
| Already noisy / low-light | 0-20% | skip | skip |
| Social ad (performance) | 20-35% | 3-5% | skip |
| Documentary / archival feel | 45-60% | 6-9% | 0.4-0.6 px |

## 5. Order of Operations

```
grade (balance, contrast, curves) -> soften (optional) -> halation -> grain -> final sharpening (skip if grain added) -> encode
```
Adding sharpening after grain amplifies the grain into digital noise - pick one.

## 6. Anti-Patterns

- Halation on every highlight including white text/UI (text turns orange and glows).
- Halation opacity 80%+ (all highlights bloom into mush).
- Uniform digital noise at 2x scale pretending to be grain.
- Adding grain before resizing/upscaling (grain gets resampled and smeared).
- Grain on top of heavy compression (CRF 23+ turns grain into blocky mush) - use CRF 16-18 with grain.
- Gate weave on a moving handheld shot (double motion, nausea).
- "Vintage" filters with scratches/dust overlays from a box (looks like a template).
- Applying halation to a mask that includes the letterbox bars (glows in the black bars).

## 7. QA Checklist

1. Halation only on highlights > 75-85 IRE; skin highlights not pink (check a face close-up).
2. Halation blur 12-30 px (1080p); blend Screen 30-55%.
3. Grain size scaled with resolution (1.2-1.8 px @1080p); strength 4-8%.
4. Text/logo/UI elements excluded from halation via mask.
5. Order: grade -> halation -> grain -> encode (no sharpening after grain).
6. Encode CRF 16-18 so grain survives compression; check a 100% crop.
7. Effect barely visible in motion, visible on pause - if it's obvious at full playback, dial it back 30%.
8. Compare graded vs original at 100% for crushed shadows or lifted blacks.
