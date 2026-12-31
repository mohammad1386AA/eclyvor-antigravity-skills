---
name: capcut-viral-transitions
description: >-
  Recreates CapCut-style viral transitions and effects for TikTok, Instagram
  Reels and YouTube Shorts: whip-zoom and whip pan, zoom punch, zoom-in/out
  bounce, glitch and chromatic aberration (RGB split), speed ramps, white flash
  frames, smooth camera shake, shake zoom, spin and blur transitions, beat-locked
  impact effects. Use when editing short-form video or asked for CapCut
  transitions, velocity/Phonk edit effects, zoom punch, beat-synced flashes or
  motion effects.
---
> **Global Taste Rule:** Always enforce root [AGENTS.md](../../../AGENTS.md) — anti-AI-slop, asymmetric human pacing, organic texture, zero template clichés.

# CapCut-Style Viral Transitions & Effects

## 0. First principles

- Every effect is punctuation tied to a **beat, a cut or a gesture**. The peak frame of the effect must land within **±1 frame** of the hit (get beat times with the `beat-sync-editing` skill).
- Stack **at most 2 effect types** on one hit (for example zoom punch + flash). Clean surrounding frames make hits feel bigger. Add one calm beat before the final drop.
- Edit vertical **1080×1920**; 30 fps for normal edits, **60 fps** for fast velocity edits. Enable motion blur (shutter 180–270°) on fast moves or add `tmix` to fast segments so cuts do not strobe.
- Keep captions out of the effect zone: text in the center-lower third (`y ≈ 62–72%`), away from the right-side buttons and bottom 15% platform UI.

## 1. Effect cookbook (CapCut name → timing → what it is)

| CapCut effect | Feel | Duration @30fps | Recipe |
| --- | --- | --- | --- |
| **Zoom punch** | impact on a hit | 4–6 frames in, 6–10 out | scale 100→112–118% instantly, exponential ease-out back to 100% |
| **Zoom in / Zoom out bounce** | playful pop | 8–12 frames | keyframes 100→115% → 95–97% → 100% (overshoot + settle) |
| **Whip zoom / whip pan** | snap to next scene | 6–10 frames total | fast pan with directional blur + zoom kick, cut/xfade at peak speed |
| **Flash (white)** | hit or scene change | 2–3 frames | white overlay at 70–100% opacity, quick falloff |
| **Chromatic aberration / RGB split** | tension, speed | 3–5 frames | shift red left and blue right 6–20 px, decay to 0 |
| **Glitch** | digital stutter | 4–6 frames | RGB split + noise + 1–2 frame horizontal slice offset + contrast bump |
| **Camera shake** | impact | 6–10 frames | decaying random/oscillating pixel offset 10–40 px with slight scale-up so edges never show |
| **Shake zoom** | big drop | 10–14 frames | zoom punch + camera shake on the same frame |
| **Spin transition** | next scene | 6–10 frames | 30–90° rotation + zoom/radial blur + cut at peak |
| **Speed ramp (velocity)** | slow on hit, fast between | 0.3–1.5 s per ramp | fast 2–6× between hits, decelerate to 0.2–0.5× landing on the hit, ramp back out |
| **Strobe burst** | hype build-up | 4–8 frames | 1–2 frame stills/frames flashing in rhythm before the drop |
| **Motion blur** | speed | on fast segments | `tmix` or `minterpolate`, not blur on everything |

## 2. FFmpeg recipes (copy-paste, vertical 1080×1920)

Use `H1`, `H2` = hit times in seconds; `N1 = H1*30` = hit frame at 30 fps. Chain filters in `-vf` in the order listed. Only enable effects inside short windows so the rest stays clean.

### Flash frame on hits

```bash
# 2–3 frame white flash, decays in ~0.12 s. Repeat the term for each hit.
ffmpeg -i in.mp4 -vf "eq=brightness='0.85*exp(-26*(t-H1))*gte(t,H1)+0.85*exp(-26*(t-H2))*gte(t,H2)'" -c:a copy out.mp4
```

For a pure white (not washed) flash, overlay a white `color` source and animate its opacity with `fade=t=out:st=H:d=0.1` and `enable='between(t,H,H+0.12)'`.

### RGB split / chromatic aberration

```bash
# 10 px split for 4 frames on each hit
ffmpeg -i in.mp4 -vf "rgbashift=rh=-10:bh=10:enable='between(t,H1,H1+0.13)'" -c:a copy out.mp4
```

### Camera shake (with 8% scale headroom)

```bash
ffmpeg -i in.mp4 -vf "\
scale=iw*1.08:ih*1.08:flags=lanczos,\
crop=1080:1920:\
'(iw-ow)/2+16*sin(2*PI*13*(t-H1))*exp(-9*max(0,t-H1))*between(t,H1,H1+0.35)':\
'(ih-oh)/2+12*cos(2*PI*11*(t-H1))*exp(-9*max(0,t-H1))*between(t,H1,H1+0.35)'" \
  -c:a copy out.mp4
```

Tune: 10–40 px amplitude for big hits, 6–10 frames decay; raise `scale` when the crop windows approach the edges.

### Zoom punch (frame-based, per hit)

```bash
# 112% pop at frame N1, exponential ease-out (~8 frames). d=1 outputs one frame per input frame.
ffmpeg -i in.mp4 -vf "\
zoompan=z='1+0.12*exp(-8*max(0,in-N1)/30)*gte(in,N1)':\
x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':d=1:s=1080x1920:fps=30" \
  -c:a copy out.mp4
```

Zoom-in/out bounce: use two terms — a 115% overshoot and a ±4% undershoot (`z='1+0.15*exp(-6*n)*cos(0.55*n)'` clamped to ≥1, or keyframe 100→115→96→100 in an NLE/CapCut/Remotion). Keep the whole bounce under 12 frames.

### Whip-zoom / whip pan transition between clip A and B

```bash
# 8-frame (0.27 s) whip at the end of clip A. Add directional blur around the seam.
ffmpeg -i a.mp4 -i b.mp4 -filter_complex "\
[0:v]scale=1080:1920,setsar=1,fps=30[a];\
[1:v]scale=1080:1920,setsar=1,fps=30[b];\
[a][b]xfade=transition=slideleft:duration=0.27:offset=OFFSET,\
avgblur=sizeX=26:sizeY=1:enable='between(t,OFFSET-0.10,OFFSET+0.20)'[v]" \
  -map "[v]" -map 1:a -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a aac -b:a 192k out.mp4
```

- `OFFSET = duration_of_A − 0.27`.
- Swap `transition=slideleft` for `zoomin`, `smoothleft`, `circleopen`, `radial` for the other CapCut-flavoured whips.
- Add a quick 3-frame 105% zoom kick on each side for an extra snap.

### Speed ramp (velocity edit)

Cut into segments and time-stretch each, then concat in one filter graph:

```bash
# 1x -> ramp to 4x -> slow 0.3x landing on the hit -> back to 1x
# setpts=PTS/4 = 4x faster; setpts=3.33*PTS = 0.3x slower.
ffmpeg -i in.mp4 -filter_complex "\
[0:v]trim=0:1.0,setpts=PTS-STARTPTS,setpts=PTS/1.5[a];\
[0:v]trim=1.0:1.15,setpts=PTS-STARTPTS,setpts=PTS/4,minterpolate=fps=60:mi_mode=mci:mc_mode=aobmc:vsbmc=1[b];\
[0:v]trim=1.15:1.45,setpts=PTS-STARTPTS,setpts=3.33*PTS,minterpolate=fps=60:mi_mode=mci:mc_mode=aobmc:vsbmc=1[c];\
[0:v]trim=1.45:2.6,setpts=PTS-STARTPTS[d];\
[a][b][c][d]concat=n=4:v=1:a=0,fps=30[v]" \
  -map "[v]" -map 0:a? -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a aac out.mp4
```

- Ease the ramp by splitting into 3–5 short segments with progressively changing speed (`PTS/1.2`, `PTS/2`, `PTS/4` …).
- Land the slowest segment's key frame **exactly on the hit**; hold 4–10 frames; ramp out.
- `minterpolate` is slow — apply it only on the slowed segments; plain `setpts` is enough on fast parts when motion blur is added with `tmix=frames=3:weights="1 1 1"`.

### Glitch burst

```bash
ffmpeg -i in.mp4 -vf "\
rgbashift=rh=-14:bh=14:enable='between(t,H1,H1+0.16)',\
noise=alls=22:allf=t+u:enable='between(t,H1,H1+0.16)',\
eq=contrast=1.15:saturation=1.1:enable='between(t,H1,H1+0.16)'" \
  -c:a copy out.mp4
```

For slice tearing, split 1–2 frames and shift horizontal crops by ±20–60 px with `crop`+`overlay` inside the same window, or do it per frame in Python/OpenCV.

### Motion blur on fast segments

```bash
# Cheap temporal blend (3 frames) inside a fast window
-vf "tmix=frames=3:weights='1 1 1':enable='between(t,S,E)'"
```

## 3. Beat-locked workflow

1. **Get the grid.** Detect tempo/beats (e.g. `librosa.beat.beat_track`, or `ffmpeg -af ebur128` + spectrum analysis for drops; the `beat-sync-editing` skill has the BPM → frame math). Pick **8–20 strong hits** for a 10–20 s edit; do not effect every beat.
2. **Choose one key moment per clip** (impact, turn, jump, look, reaction) and cut so that frame lands on a hit.
3. **Write an EDL** (JSON/CSV: clip, in/out, hit time, effect, amplitude). Change the JSON, not the timeline, when tuning.
4. **Apply effects** only in windows around hits, using the recipes above or a NLE/CapCut/After Effects/Remotion equivalent.
5. **Verify before delivering:** extract frames at `hit − 2, hit − 1, hit, hit + 1` with `ffmpeg -vf "select='between(n,N-2,N+1)'"` or a contact sheet; check the peak frame is on the hit, no black frames, no clipped edges from shake/zoom.

## 4. Quality bar

- Peak frame within ±1 frame of the hit; no more than 2 effect types stacked per hit.
- Zoom punch ≤ 115–120% for subtle, up to 150% only for crash zooms; never zoom past 200% at 30 fps (mush).
- Shake/zoom always has scale headroom (5–10%) so borders never creep in.
- Motion blur consistent through ramps; no strobing on slow-mo (use 60 fps interpolated frames).
- One calm moment before the final drop; end on the strongest hit.
- Master audio to **−14 LUFS** integrated, true peak **≤ −1 dBTP** (see `audio-mixing-mastering`).
- Export: H.264 (`libx264`), `yuv420p`, `AAC 48 kHz 192 kbps`, `-movflags +faststart`.
