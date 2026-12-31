---
name: lut-workflow-match-cameras
description: Builds a proper LUT workflow - conversion LUT vs creative LUT, applying log conversion correctly, generating a project look LUT, matching multi-camera footage (Sony/Canon/iPhone) with charts, and organizing LUT folders. Use when footage from several cameras must look like one film.
---

# LUT Workflow & Matching Cameras

Two kinds of LUTs, never confused:
1. **Conversion (technical) LUT**: log/gamut -> Rec.709 (e.g. S-Log3 -> Rec.709, C-Log3 -> Rec.709). Applied first, 100%.
2. **Creative (look) LUT**: a color grade baked into a cube. Applied after conversion, usually 60-100% intensity.
Applying a creative LUT straight to log footage is the #1 amateur mistake.

## 1. Identify Each Camera's Color Space

```bash
ffprobe -v error -select_streams v:0 -show_entries stream=codec_name,color_primaries,color_transfer,color_space,pix_fmt -of default=nw=1 clip.mp4
```
| Camera | Mode | Conversion needed |
| --- | --- | --- |
| Sony | S-Log3/S-Gamut3.Cine | `S-Gamut3.Cine/S-Log3 -> Rec.709` LUT (Sony official) |
| Canon | C-Log3 / C-Log2 | `Cinema Gamut -> Rec.709` LUT |
| Fuji | F-Log / F-Log2 | official F-Log -> Rec.709 |
| Panasonic | V-Log | V-Log -> Rec.709 |
| iPhone | ProRes Log / Apple Log | Apple Log -> Rec.709 (Apple's LUT) or Color Space Transform |
| DJI | D-Log / D-Log M | DJI official conversion |
| Regular Rec.709 | "standard" profile | no conversion (still match contrast/sat) |

- Put conversion LUTs in `LUTs/conversion/<camera>/` and creative looks in `LUTs/looks/<name>.cube`.
- Exposure normalization before LUT: set each clip's exposure so the grey card/chart reads **45-50 IRE** (log footage: middle grey S-Log3 ≈ 41% / 420 mV; with a chart, use the ColorChecker).

## 2. Match Process (multi-camera)

1. **Shoot a ColorChecker** (or grey card) at the start of each camera's roll under the same light.
2. In the timeline, convert each camera to Rec.709 (conversion LUT/Color Space Transform).
3. Balance each clip: exposure (chart grey to 45-50 IRE), white balance (chart white neutral), contrast.
4. Build the **look on the hero camera** (the one with the most screen time), then copy that node stack to other cameras and convert the look to a LUT.
5. Compare: put one frame from each camera side by side (Resolve Lightbox or a 4-up grid) and check the ColorChecker swatches: R/G/B values within ~3-5% of each other.
6. Fine-trim per camera: match sat, skin hue via qualifier, noise/grain.
7. Apply the same grain/sharpening across all cameras at the timeline level.

## 3. Generating a Look LUT (Resolve)

- Grade the hero clip with the node tree: Conversion -> Balance -> Look -> Output trim.
- In the Color page: right-click clip -> `Generate LUT` -> `33x33x33` `.cube` -> name `eclyvor_obsidian_gold_v1.cube`.
- Test the LUT on 3 other clips (different cameras); if it breaks (clip/saturation), lower intensity to 70-85% or generate from a wider graded range.
- Keep a version number; never overwrite a LUT a project depends on.

## 4. Applying LUTs in Each App

| App | Where | Notes |
| --- | --- | --- |
| Resolve | `LUT` panel (drag onto clip/node) or `Clip > LUT` | 3D LUT via Color Space Transform node is preferred (no LUT banding) |
| Premiere | `Lumetri Scopes > Basic > Input LUT` (conversion), `Creative > Look LUT` (creative) | Input LUT is applied before Lumetri's own controls |
| After Effects | `Lumetri Color` same split, or `Apply Color LUT` on an adjustment layer | For log, convert first, then look |
| FFmpeg | `lut3d=file=look.cube:interp=tetrahedral` | Combine with `zscale`/conversion; tetrahedral interpolation for smoother gradients |
| CapCut/mobile | Import LUT (.cube) via Effects/LUT | Check color space tagging first |

FFmpeg example:
```bash
ffmpeg -i slog.mp4 -vf "zscale=tin=arib-std-b67:pin=bt2020:min=bt2020nc:t=bt709:p=bt709:m=bt709:r=tv,lut3d=file=look_v1.cube:interp=tetrahedral,format=yuv420p" ...
```
(For S-Log3 without zscale support, use Sony's conversion cube first: `lut3d=conversion.cube,lut3d=look.cube`.)

## 5. Common LUT Pitfalls

- **Band/clip**: a LUT built on 8-bit footage applied to a wide dynamic range -> clipped highlights. Build/generate from a wide-gamut source or use a 3D LUT node with Color Space Transform.
- **Rec.709 LUT on log**: washed out or crushed - always convert.
- **LUT + white balance error**: a LUT bakes in a temp; correct WB in the node before the LUT.
- **Different LUT versions across shots**: one clip gets look v1, another v2 -> visible mismatch.
- **Over-intensity**: look LUT at 100% often too much; try 60-85% and combine with manual balance.
- **Phone/consumer clips**: iPhone footage tone-mapped in-camera won't match a cinema camera with a LUT without heavy matching.

## 6. Matching Without a Chart

- Use a common element across cameras: skin (the same person), a white wall, a grey road.
- Pick a mid-frame from each camera, put them 4-up, and match by eye with scopes: grey -> 45-50 IRE neutral; white -> 85-95 IRE neutral; skin on the line.
- Spend 80% of the effort on **exposure and white balance**; LUTs only finish the look.

## 7. Anti-Patterns

- Creative LUT dropped onto untouched log files.
- LUT applied at 100% + manual curves on top + another LUT (stacked beyond control).
- Different conversion LUTs from random websites for the same camera.
- Forgetting to normalize exposure before the LUT (LUT behaves differently at different brightness).
- Not versioning LUT files (project breaks on an overwrite).
- Grading in a different color space than the LUT expects (DaVinci Wide Gamut vs Rec.709).
- Applying a 17-point LUT to 10-bit footage without tetrahedral interpolation (banding).

## 8. QA Checklist

1. Every camera identified: color space/transfer confirmed via ffprobe or camera settings.
2. Conversion LUT/zscale applied before the look; exposure normalized per clip (grey 45-50 IRE).
3. Look LUT generated from the hero camera at 33-point; versioned filename.
4. Look intensity 60-85% where 100% breaks.
5. 4-up compare: ColorChecker swatches within 3-5%, skin on the line across cameras.
6. Same grain/sharpening at the timeline level.
7. LUTs stored in `LUTs/conversion/` and `LUTs/looks/`; project references relative paths.
8. Final frames from each camera checked at 100% for banding/clipping.
