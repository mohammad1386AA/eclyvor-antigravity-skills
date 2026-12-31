---
name: ffmpeg-frame-interpolation-slowmo
description: Makes smooth slow motion from any frame rate using FFmpeg motion-compensated interpolation (minterpolate) - exact settings for 30->60/120 fps, speed-ramp math with setpts, artifact avoidance on hands/edges, and frame blending fallback. Use for cinematic slow-mo without shooting high-fps.
---

# FFmpeg Frame Interpolation Slow-Mo

You can only slow a clip by `source_fps / target_fps` cleanly without interpolation. Below that you must synthesize frames: **minterpolate (motion-compensated)** for clean footage, **blend** for a soft ghosty look, **dup** (never).

## 1. The Frame Math

| Source | Output timeline | Clean slow-mo (no interp) | With minterpolate |
| --- | --- | --- | --- |
| 30 fps | 30 fps | 50% (15 real fps -> judder) | 25-50% |
| 60 fps | 30 fps | 50% (30 real) | 20-50% |
| 120 fps | 30 fps | 25% | 10-25% |
| 240 fps | 30 fps | 12.5% | 5-12% |

Rule: target effective fps after slowdown should be >= 24-30. `speed * source_fps >= 24` for clean, else interpolate.

## 2. minterpolate Recipe

```bash
# 60fps source -> 25% speed on a 60fps timeline (4x duration), motion-compensated
ffmpeg -i in60.mp4 -vf "setpts=4*PTS,minterpolate=fps=60:mi_mode=mci:mc_mode=aobmc:me_mode=bidir:vsbmode=0:scd=fdiff:search_param=32" \
  -c:v libx264 -crf 17 -preset slow -an slow_25pct.mp4
```

| Option | Value | Meaning |
| --- | --- | --- |
| `fps` | 30/60/120 | Output frame rate (must be >= original) |
| `mi_mode` | `mci` | Motion-compensated interpolation (best) |
| `mc_mode` | `aobmc` | Adaptive overlapped block MC (best edges); `obmc` faster |
| `me_mode` | `bidir` | Bidirectional search (best); `bilat` faster |
| `vsbmode` | `0` (variable size) | Better on mixed motion; `1` fixed block |
| `search_param` | 32 | Motion search radius; higher = slower, more robust |
| `scd` | `fdiff` | Scene-change detection (prevents morphing across cuts) |

- CPU cost is high: a 10s 1080p clip can take minutes; test on 2s first with `-t 2`.
- If the source has cuts, split at the cuts and interpolate each shot, or keep `scd=fdiff` (still not perfect).

## 3. Speed Ramp With Interpolation

Do interpolation on the whole clip at the highest needed rate, then apply the speed ramp with `setpts` + `trim` segments, or use `minterpolate` with a time-varying `fps`? `minterpolate` fps is constant, so:
1. Interpolate the clip to the max rate you need (e.g. 120 fps): `-vf "minterpolate=fps=120:mi_mode=mci:mc_mode=aobmc:me_mode=bidir"`.
2. Then speed-ramp the 120 fps clip with `setpts` segments and `concat` (or a NLE) - now 25% speed still has 30 unique fps.

```bash
# slow segment 4x from a 120fps-interpolated clip, then back to 1x
ffmpeg -i interp120.mp4 -filter_complex \
"[0:v]trim=start_frame=0:end_frame=60,setpts=(PTS-STARTPTS)*4[a];\
 [0:v]trim=start_frame=60,setpts=PTS-STARTPTS[b];\
 [a][b]concat=n=2:v=1:a=0,fps=30" -c:v libx264 -crf 17 -an ramp.mp4
```

## 4. Blend Mode (artistic, cheap)

```bash
ffmpeg -i in.mp4 -vf "setpts=2*PTS,minterpolate=fps=60:mi_mode=blend" -c:v libx264 -crf 18 out.mp4
```
- `mi_mode=blend` gives a dreamy cross-fade between frames; good for soft/motion-blur sequences, bad for crisp action.
- `mi_mode=dup` just repeats frames - judder. Only for static interview shots, or never.

## 5. Where It breaks (and fixes)

| Artifact | Cause | Fix |
| --- | --- | --- |
| Warping around hands/arms | occluding motion | Raise `search_param`; cut around the moment; mask with a real-time insert |
| Morphing on cuts | scene change | `scd=fdiff`, or split at cuts |
| Wobbling background lines | large uniform areas | `mc_mode=aobmc:vsbmode=0`; lower `search_param`? or use `blend` for that section |
| Text/logo warping | interpolation doesn't know UI | Avoid slow-mo on graphics; overlay graphics after interpolation |
| Very slow encode | 1080p+/long clip | Crop first, test 2s, use `obmc`/`bilat`, or a GPU interpolator |

## 6. Audio in Slow Motion

- Audio is not stretched: cut it and replace with a riser/whoosh or low-pass slow-down (resample: `asetrate=48000*0.5,aresample=48000` drops pitch - use only for sound design, never dialogue).
- For slow-mo dialogue (rare), use a time-stretch tool with pitch preservation (not ffmpeg's default).

## 7. Workflow Checklist

1. Check the source fps (`ffprobe -select_streams v -show_entries stream=r_frame_rate`).
2. Compute target speed = target_fps / source_fps (e.g. 30/60 = 0.5) - if >= target speed, no interpolation needed.
3. Test 2 seconds with the chosen minterpolate settings before full render.
4. Split at cuts or add `scd=fdiff`.
5. Interpolate first, then ramp/cut, then add graphics.
6. Audio redesigned (no stretched dialogue).

## 8. Anti-Patterns

- Slowing 30 fps footage to 20% without interpolation (5 fps slideshow).
- `mi_mode=mci` with `me_mode=bilat` on detailed textures (blocky artifacts) - use `bidir`.
- Running minterpolate on a whole 5-minute clip when only 3 seconds need it.
- Interpolating already-blurry footage (interpolation invents mush).
- Forgetting that graphics/text overlaid before interpolation will warp.
- Using `dup` mode thinking it "smooths" (it doesn't).
- Encoding `-r 60` at the output instead of inside minterpolate while setpts slows (mismatch).
