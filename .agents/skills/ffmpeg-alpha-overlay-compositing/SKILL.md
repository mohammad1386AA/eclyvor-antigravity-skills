---
name: ffmpeg-alpha-overlay-compositing
description: Composites transparent elements with FFmpeg - overlay PNG/WebM/ProRes 4444 on video, alpha channel handling, chroma key in one step, time-gated overlays (enable between), scaling/positioning and alpha output formats. Use for logos, lower thirds, stickers and keyed footage.
---

# FFmpeg Alpha Overlay Compositing

FFmpeg overlay is **layer graph math**. The keys: input 0 is the base, input 1 is the top layer, `overlay=...` node output is the composite, and every alpha source must actually carry `yuva`/`rgba` or `bgra` pixels.

## 1. PNG / Still Overlay (logo, lower third)

```bash
ffmpeg -i base.mp4 -i logo.png -filter_complex \
"[0:v][1:v]overlay=W-w-40:H-h-60:format=auto" \
  -c:v libx264 -crf 18 -c:a copy out.mp4
```
- Position expressions: `W-w-40` (right margin 40) `H-h-60` (bottom margin 60); `(W-w)/2:(H-h)/2` center.
- `format=auto` handles RGB->YUV conversion; if colors look off, add `format=yuv420` and ensure the PNG is sRGB. `format=rgb` forces an RGB overlay path (slower but color-accurate for PNG logos).
- Scale the logo first: `[1:v]scale=240:-1,format=rgba[logo];[0:v][logo]overlay=...`.
- A solid shadow for a PNG: `[1:v]split[a][b];[b]colorchannelmixer=aa=0.45,boxblur=8[sh];[sh]...` or draw a drop shadow via Photoshop beforehand (simpler).

## 2. Time-Gated Overlays (appear only in a range)

```bash
ffmpeg -i base.mp4 -i lowerthird.mov -filter_complex \
"[0:v][1:v]overlay=100:860:enable='between(t,2.0,5.5)'" \
  -c:v libx264 -crf 18 -c:a copy out.mp4
```
- `enable='gte(t,2)*lt(t,5.5)'` or `enable='between(t,2.0,5.5)'`; `t` starts at 0 for the base input.
- Add fades on the overlay itself with alpha: `[1:v]fade=t=in:st=2.0:d=0.3:alpha=1,fade=t=out:st=5.2:d=0.3:alpha=1[l];[0:v][l]overlay=...:enable='between(t,2.0,5.6)'`.
- Offset a delayed overlay: `[1:v]setpts=PTS+2.0/TB[l]` then overlay with `enable`.

## 3. Video Alpha Sources

| Format | Decode | Notes |
| --- | --- | --- |
| ProRes 4444 `.mov` (with alpha) | `-i layer.mov` (pix_fmt `yuva444p10le`) | Best quality, large files |
| WebM VP9 `yuva420p` | `-c:v libvpx-vp9 -i layer.webm` | Web-friendly, alpha supported |
| APNG / animated PNG | `-i layer.apng` | Short loops only |
| PNG sequence | `-framerate 30 -i frames/%04d.png` | Most reliable alpha, heavy disk |
| HEVC with alpha (Apple) | `-c:v hevc -i layer.mov` | macOS players only |

```bash
ffmpeg -i base.mp4 -c:v libvpx-vp9 -i overlay_alpha.webm -filter_complex \
"[0:v][1:v]overlay=0:0:format=auto:shortest=1" -c:v libx264 -crf 18 -c:a copy out.mp4
```

## 4. Chroma Key + Composite in One Pass

```bash
ffmpeg -i bg.mp4 -i greenscreen.mp4 -filter_complex \
"[1:v]chromakey=0x00B140:0.30:0.10,despill=type=green:mix=0.6[key];\
 [key]scale=540:-1[k2];\
 [0:v][k2]overlay=W-w-40:H-h-40:shortest=1" \
 -c:v libx264 -crf 18 -c:a aac -b:a 192k out.mp4
```
- `chromakey=color:similarity:blend`; typical similarity 0.25-0.35, blend 0.05-0.12.
- `despill=type=green:mix=0.5-0.8` removes green fringe.
- For better edges: `colorkey` + `format=argb` path uses alpha-aware RGB, slower.

## 5. Alpha Output (render with transparency)

- WebM VP9 alpha:
```bash
ffmpeg -i comp.mov -c:v libvpx-vp9 -pix_fmt yuva420p -b:v 0 -crf 30 -an out.webm
```
- ProRes 4444:
```bash
ffmpeg -i comp.mov -c:v prores_ks -profile:v 4444 -pix_fmt yuva444p10le -qscale:v 12 -an out.mov
```
- PNG sequence:
```bash
ffmpeg -i comp.mov -pix_fmt rgba frames/%04d.png
```
- Verify alpha really exists: `ffprobe -v error -show_entries stream=pix_fmt -of csv=p=0 out.webm` (should show `yuva420p`).

## 6. Multiple Overlays (performance)

- Chain overlays in order (bottom layer first). Each `overlay` is a filter node; 10+ overlays is slow.
- Pre-composite static layers into one PNG and overlay once.
- Use `overlay` with `shortest=1` when the top layer is shorter to end cleanly.
- For an overlay that must follow motion, drive x/y with expressions: `x='100+50*sin(2*PI*t/2)'` (bobbing), `y='H-h-40'`.

## 7. Coordinate Cheat Sheet (per overlay expression)

| Target | x | y |
| --- | --- | --- |
| Center | `(W-w)/2` | `(H-h)/2` |
| Top-left with margin 40 | `40` | `40` |
| Top-right | `W-w-40` | `40` |
| Bottom-center (above UI) | `(W-w)/2` | `H-h-200` |
| Lower-left | `60` | `H-h-140` |

## 8. Anti-Patterns

- Overlaying a PNG with an **opaque** background (no alpha) - it covers the whole frame with a white box.
- Using `-i logo.png` with a pixel format that drops alpha (`yuv420p` without `format=rgba`) - the PNG's alpha is honored by default but a `format=yuv420p` before overlay discards it.
- Forget `overlay` needs `-filter_complex` when combining multiple inputs.
- Overlay with time ranges using frame numbers while the base is VFR (use `t` seconds, or `-fps_mode cfr`).
- Forgetting `-shortest`/`-t` so the output length is the longest input.
- `enable` typo `between(t,2,5)` with the wrong variable name (`T` vs `t`) - use lowercase `t`.
- Chroma key with similarity 0.8 (eats the subject) or 0.05 (green edges remain).
- Re-encoding audio unnecessarily (`-c:a copy` when the audio is already AAC).
- RTX/hardware frames + overlay filter: convert back with `hwdownload,format=yuv420p` first.

## 9. QA Checklist

1. Base is input 0; every overlay carries alpha (`rgba`/`yuva`).
2. Position expression correct: margins inside the safe zone.
3. Time gates use `t` seconds and match the intended timestamps.
4. Chroma-key similarity 0.25-0.35 + despill 0.5-0.8.
5. Alpha fades on top layers (not the whole composite).
6. Output pix_fmt `yuv420p` (or `yuva420p` for alpha deliverables).
7. `ffprobe` shows the expected duration (`-shortest` used).
8. Play and inspect a frame right at the overlay's in and out points.
