---
name: split-screen-retention-edits
description: Edits split-screen and duet/stitch-style retention layouts for short-form video - gameplay + facecam, reaction + source, side-by-side demo, duet grids - with exact crop math for 1080x1920, active-speaker highlighting, and sync rules.
---

# Split-Screen Retention Edits

Split-screen keeps two stories on screen at once: the viewer's eye ping-pongs and you win seconds of retention. But bad math or lazy 50/50 splits kill the format. Every layout below is built for **1080x1920** vertical and **16:9** horizontal.

## 1. Layout Cookbook

| Layout | Vertical 1080x1920 | Horizontal 1920x1080 | Best for |
| --- | --- | --- | --- |
| Top/bottom 40/60 | top 1080x768, bottom 1080x1152 | n/a | facecam + gameplay |
| Top/bottom 50/50 | 1080x960 x2 | n/a | reaction + clip |
| Left/right 50/50 | 540x1920 x2 | 960x1080 x2 | duet, debate |
| PiP corner | main 1080x1920 + 320x320 inset at 6% margin | main + 420x420 | tutorial + face |
| 3-up reel grid | 3x 1080x640 rows | 3x 640x1080 cols | listicle clips, recap |

## 2. Crop Math That Preserves Faces

- Source 16:9 -> 9:16 full crop: `crop=ih*9/16:ih` (e.g. 3840x2160 -> `crop=1215:2160`), then `scale=1080:1920`.
- For a 1080x768 top tile from 16:9: scale to width 1080 (`scale=1080:-2` -> 1080x608) then pad to 768 (`pad=1080:768:0:(768-ih)/2:color=0x0B0B0D`) - never stretch.
- Facecam should occupy **>= 32% of tile height** or the face reads as a dot on mobile.
- Gameplay HUD: keep the minimap or scoreboard visible; crop toward screen center, not the top-left.

```bash
# facecam top 40%, gameplay bottom 60%, 1080x1920
ffmpeg -i cam.mp4 -i game.mp4 -filter_complex \
"[0:v]scale=1080:768:force_original_aspect_ratio=increase,crop=1080:768[c];\
 [1:v]scale=1080:1152:force_original_aspect_ratio=increase,crop=1080:1152[g];\
 [c][g]vstack=shortest=1[out]" -map "[out]" -map 0:a -c:v libx264 -crf 18 -preset fast split.mp4
```

## 3. Active-Speaker Highlight

- Add a 4-6 px border in accent `#E5B94C` around the tile currently talking; dim the inactive tile 12-18% (`eq=brightness=-0.06:saturation=0.85`).
- Switch highlight on speaker change with 2-4 frame fade (no hard flash).
- Vertical: accent bar under the active tile, 6 px tall, full tile width.
- Do not dim gameplay below 0.8 brightness - kills readability of small HUD text.

## 4. Sync Rules

- Facecam and gameplay must be frame-locked in the same timeline; drift tolerance <= 1 frame over 60s.
- Record a clap or use a shared timestamp; verify with a hand-clap visible in both tracks at frame N.
- When reaction cut uses the source clip, offset the source so the reaction audio lines up with the moment the reactor sees it, not the moment they heard it.
- Reaction + source layout: run source audio at **-3 dB** under the reactor's voice, or duck source to -25 dB when the reactor speaks (sidechain keyed to reaction voice).

## 5. Duet / Stitch Rules

- Original audio: 100% level; duet partner reaction audio: -4 to -6 dB unless they respond.
- Original frame gets a 6 px outline or "Original @handle" label 32-40 px for attribution (platform policies also prefer credit).
- For TikTok/Reels duet: place the original (usually top or left) and your addition in the adjacent slot; do not mirror either one.
- Stitch hook: the first 1-1.5s is the original clip then your reaction; the first text must label the reaction ("wait for it") or the point.

## 6. Caption Placement Per Layout

- Top/bottom: captions go **inside the active tile**, not across the seam.
- Left/right: captions under each speaker's tile (max 2-3 words) or bottom-center spanning both at `y = 68%` only if both are quiet.
- PiP: captions on the main frame center-lower `y = 60%-66%`, never over the PiP.

## 7. Retention Edits for Split-Screen

- Swap the bigger tile at the emotional peak (zoom-in on the reaction 1.12x for 0.8s).
- Add an inset reaction "pop" (scale 0 -> 1.05 -> 1 over 8 frames) when the second speaker gasps or laughs.
- Cut to full-screen of one side for 1.5-2.5s when a single moment matters - escape the grid rhythmically.
- Every 10-15s change *something* in the grid: tile ratio, border color, PiP position.

## 8. Anti-Patterns

- Stretching a 16:9 clip to 9:16 (distorted faces, immediate scroll).
- 50/50 split where one stream is static for 30s.
- Seam covered by captions or platform UI.
- Gameplay crop that hides the minimap/ammo, or facecam that leaves only the top half of the head.
- Speaker highlight flickering every word.
- Original audio buried under music (duet viewers came for the original).

## 9. QA Checklist

1. All tiles are correct aspect (no stretch), seams on the 1080-grid.
2. Face occupies >= 32% of its tile height in facecam.
3. Highlight follows the active speaker within 2 frames.
4. Frame-lock verified at 0s, 30s and end.
5. Audio levels: reaction voice -14 LUFS lead, source/music ducked.
6. Captions fit inside tiles and clear of platform UI.
7. A layout change or escape cut happens at least every 15s.
