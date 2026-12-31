---
name: ffmpeg-vertical-crop-reframe
description: Converts 16:9 footage to 9:16 (and 1:1/4:5) with FFmpeg - center crop, animated pan-follow crops, blurred-background fills, letterbox-free split screen and exact scale/crop math for 1080x1920. Use when reframing landscape video for Reels/TikTok/Shorts.
---

# FFmpeg Vertical Crop & Reframe

Landscape to vertical is a **crop or a composition** decision. Center crop loses the sides; pan-follow keeps a moving subject; blur-fill keeps the whole frame. Know the math and pick the right one per clip.

## 1. The Math

For a 16:9 source of height `H`, a 9:16 crop width is `H * 9 / 16`:
- 1920x1080 -> `607.5 x 1080` -> crop `606 x 1080` then scale to 1080x1920 (1.78x upscale) or crop `608 x 1080`.
- 3840x2160 -> crop `1215 x 2160` -> scale 1080x1920 (clean, no upscaling loss).
- 2560x1440 -> crop `810 x 1440` -> scale 1080x1920.
- Aim: **source height >= 1920** for a clean 1080x1920 output.

## 2. Center Crop (static subject)

```bash
ffmpeg -i in.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920:flags=lanczos,setsar=1" \
  -c:v libx264 -crf 18 -preset slow -c:a aac -b:a 192k out.mp4
```
- For 4:5 (1080x1350): `crop=ih*4/5:ih,scale=1080:1350`.
- For 1:1: `crop=ih:ih,scale=1080:1080`.

## 3. Pan-Follow Crop (moving subject)

Animate the crop x position with an expression. `crop` evaluates per frame when x uses `t`:

```bash
# slow linear pan left->right over the clip
ffmpeg -i in.mp4 -vf "crop=ih*9/16:ih:x='(in_w-out_w)*(t/12)':y=0,scale=1080:1920:flags=lanczos" out.mp4
```
- Clamp the range: `x='clip((in_w-out_w)*(t/12),0,in_w-out_w)'`.
- Ease with a smoothstep: `x='(in_w-out_w)*(3*clip(t/12,0,1)^2 - 2*clip(t/12,0,1)^3)'`.
- Better: track the subject with face/object detection in another tool (or CapCut Auto Reframe) and export a keyframed crop; FFmpeg has `crop` time expressions but no built-in face tracker on all builds. Check: `ffmpeg -filters | grep facedetect`.

## 4. Dynamic Center (subject moves horizontally)

Use crop's `x` with `(in_w-out_w)/2` for center, and jump the x by discrete keyframes using nested `if()`:
```bash
x='if(lt(t,4),0,if(lt(t,8),(in_w-out_w),0))'
```
- Instead of one slow pan, cut between 2-3 crop positions at natural cut points (looks intentional).

## 5. Blurred Background Fill (keep full width)

```bash
ffmpeg -i in.mp4 -filter_complex \
"[0:v]split=2[bg][fg];\
 [bg]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,boxblur=40:2,eq=brightness=-0.12[bg2];\
 [fg]scale=1080:-2:flags=lanczos[fg2];\
 [bg2][fg2]overlay=(W-w)/2:(H-h)/2:shortest=1,setsar=1" \
 -c:v libx264 -crf 18 -c:a aac -b:a 192k out.mp4
```
- Blur `boxblur=40:2` (radius:power) or Gaussian `gblur=sigma=30`; dim background -0.1 to -0.15.
- Place the sharp 16:9 strip in the **upper-middle** (overlay y = `(H-h)*0.32`) to leave the lower third free for captions.

## 6. Stacked Split (two 16:9 clips in 9:16)

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v]scale=1080:608:force_original_aspect_ratio=increase,crop=1080:608[a];\
 [1:v]scale=1080:608:force_original_aspect_ratio=increase,crop=1080:608[b];\
 [a][b]vstack=inputs=2,scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1216,pad=1080:1920:0:(oh-ih)/2:0x0B0B0D[out]" \
 -map "[out]" -map 0:a -c:v libx264 -crf 18 out.mp4
```
(Adjust the vertical placement so faces sit in the upper tile's center.)

## 7. Common Mistakes

- Forgetting `setsar=1` -> non-square pixels and stretching on upload.
- Upscaling 720p to 1080x1920 (blurry) - use blur-fill instead of a hard crop when the source is small.
- Crop width not even (e.g. 607) -> libx264 error: use even numbers (`crop=606:1080`).
- Panning too fast (the crop window moves faster than the eye can follow); keep pan speed <= 4% of frame width per second.
- Text burned before reframing ends up off-screen; caption after the crop.
- Ignoring the platform safe zones (bottom 20%, right 15%).
- Using `scale=1080:1920` alone on 16:9 (squashes the image).

## 8. QA Checklist

1. Output is exactly 1080x1920, SAR 1:1, square pixels.
2. Source height >= 1920 (or blur-fill used instead of upscaled crop).
3. Crop width and height both even numbers.
4. Subject stays inside the center safe core; face never clipped by the pan.
5. Pan speed <= 4%/s; clamped at frame bounds.
6. Captions and text added after the reframe.
7. `ffprobe` confirms 1080x1920, yuv420p, correct fps and audio.
8. Watch once on a phone in the actual app.
