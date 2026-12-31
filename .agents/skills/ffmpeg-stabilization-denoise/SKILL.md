---
name: ffmpeg-stabilization-denoise
description: Stabilizes shaky footage and cleans noise with FFmpeg - vidstabdetect/vidstabtransform two-pass, hqdn3d/nlmeans/atadenoise, temporal vs spatial denoise, deband/dither and sharpening after denoise. Includes exact parameter starting points and pitfalls.
---

# FFmpeg Stabilization & Denoise

Stabilize **first** (on original resolution), then denoise, then grade/sharpen last. Both are two-pass or destructive; always keep the original and only touch what is actually noisy or shaky.

## 1. Stabilization: vidstab Two-Pass

```bash
# Pass 1: analyze motion (writes transforms.trf)
ffmpeg -i shaky.mp4 -vf "vidstabdetect=shakiness=10:accuracy=15:result=transforms.trf:mincontrast=0.2" -f null -

# Pass 2: apply + crop + zoom to hide the borders
ffmpeg -i shaky.mp4 -vf "vidstabtransform=input=transforms.trf:zoom=5:smoothing=30:maxshift=60:maxangle=8,unsharp=5:5:0.8:3:3:0.4" -c:a copy -c:v libx264 -crf 18 -preset medium stable.mp4
```

| Parameter | Range | Effect |
| --- | --- | --- |
| `shakiness` | 1-10 (default 5) | Higher = assumes more shake, tracks more aggressively |
| `accuracy` | 1-15 (default 9) | Higher = slower, more precise tracking |
| `smoothing` | 10-60 | Higher = smoother but more crop; 20-40 typical, 60+ feels like a tripod |
| `zoom` | 2-10 | Zoom % to remove borders; must be > maxshift effect on borders (5-8 typical) |
| `maxshift` | default auto | Max pixels translation per frame; 40-80 for handheld, 100+ for running |
| `maxangle` | 0-180 | Max rotation correction in degrees |

- Check `logfile.txt` after pass 1 for "Detected optimal zoom" - use a value slightly higher.
- Optional `optzoom=1` (auto optimum zoom) and `zoomspeed=0.05` (adapt zoom over time) for handheld walking.
- For a fixed-camera shot (tripod wind shake): `smoothing=10-15` and low `zoom=2-3` - don't over-stabilize.
- Apply stabilization **before** speed ramps/cuts and on the full clip; cut after.

## 2. Denoise Options

| Filter | Type | Best for | Speed |
| --- | --- | --- | --- |
| `hqdn3d=4:3:6:4.5` | temporal + spatial YUV | General noise, fast | Fast |
| `atadenoise=0a=0.02:0b=0.04:1a=0.02:1b=0.04:2a=0.02:2b=0.04` | adaptive temporal | Mild grain, high quality | Medium |
| `nlmeans=s=4:p=7:r=15` | non-local means (patch) | Heavy noise in dark areas | Slow |
| `bm3d` (in FFmpeg 6+: `vf_bm3d`) | block-matching | Highest quality for still/grain-free | Very slow |
| `fftdnoiz` | frequency-domain (needs lib) | Chroma noise | Medium |

```bash
# Mild video noise (social export)
ffmpeg -i in.mp4 -vf "hqdn3d=3:2:4:3" -c:a copy -c:v libx264 -crf 18 out.mp4

# Chroma blotch removal in dark footage
ffmpeg -i in.mp4 -vf "hqdn3d=2:1:6:3" -c:a copy out.mp4   # luma light, chroma heavier

# High quality, slow
ffmpeg -i in.mp4 -vf "nlmeans=s=3.5:p=5:r=13" -c:a copy -c:v libx264 -crf 17 out.mp4
```

- `hqdn3d=luma_spatial:chroma_spatial:luma_temporal:chroma_temporal`; typical ranges: spatial 2-6, temporal 3-6.
- Higher temporal values = more ghosting on moving subjects. For fast motion keep temporal <= temporal_2x spatial.
- Denoise **before** upscaling and sharpening; sharpen after with `unsharp=5:5:0.4:3:3:0.2` (subtle).

## 3. Chroma-Specific Cleanup

- Chroma noise (color blotches) is low-frequency: `hqdn3d=0:0:0:4-6` or a dedicated `chromashift`/`bm3d` chroma pass.
- 4:2:0 source chroma is already half-res; don't over-sharpen chroma (`unsharp` chroma params `3:3:0.2`).

## 4. Grain Preservation

If the source has intentional film grain, denoising ruins texture. Options:
- Light denoise only (`hqdn3d=2:1:2:2`), then re-add grain: `noise=alls=6:allf=t+u`.
- Use `atadenoise` which preserves detail better than `hqdn3d` at low values.
- Never nlmeans/bm3d a source with intended grain.

## 5. Order of Operations (critical)

```
stabilize (vidstab) -> denoise -> deband/dither -> grade -> sharpen -> add back grain -> encode
```
Example combined:

```bash
ffmpeg -i shaky.mp4 -vf "vidstabtransform=input=transforms.trf:zoom=6:smoothing=28:maxshift=60,\
hqdn3d=3:2:4:3,unsharp=5:5:0.5:3:3:0.15,noise=alls=4:allf=t+u" \
  -c:v libx264 -crf 17 -preset slow -c:a copy out.mp4
```

## 6. Debanding (for gradients/sky)

- 8-bit h264 often bands on sky gradings: `gradfun=strength=0.6:radius=16` or `deband=1thr=0.02:2thr=0.02:3thr=0.02:range=16`.
- Add `dither` after deband; or add grain (`noise=alls=3:allf=t`) which dithers naturally.

## 7. Anti-Patterns

- Only applying `vidstabtransform` without a prior `vidstabdetect` pass (no transform file -> error or no effect).
- `zoom=0` (borders show as black corners).
- `smoothing=100` (wobbling rubber-band motion, lots of crop).
- Denoising a clean source (loses detail, costs time).
- `nlmeans` with `s=10` (waxy plastic skin).
- Sharpening before denoise (amplifies the noise you then can't remove).
- Stabilizing a clip that should stay handheld (loses energy in handheld vlogs).
- Stabilizing per-shot sections after cutting (motion analysis breaks at cuts).

## 8. QA Checklist

1. Pass 1 `vidstabdetect` run and `transforms.trf` exists.
2. Pass 2 `zoom` >= recommended optimum; no black corners at any frame.
3. Stabilization applied before cuts/denoise; smoothing 20-40 for handheld.
4. Denoise strength minimal: skin texture and edges preserved.
5. Check dark areas at 100%: no blotchy chroma, no ghosting on moving subjects.
6. Sharpen subtle (`0.3-0.6` amount); no halos.
7. Grain re-added if the look needs it (3-6% at 1080p).
8. Side-by-side stills before/after saved for review.
