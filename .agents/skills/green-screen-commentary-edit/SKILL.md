---
name: green-screen-commentary-edit
description: Produces green-screen reaction/commentary edits (creator on chroma key over a source clip) - keying settings, edge cleanup, background dimming, caption and callout placement, and commentary pacing. Use for YouTube/TikTok commentary channels, reaction essays and video breakdowns.
---

# Green-Screen Commentary Edit

Creator keyed on a backdrop of the clip they are discussing. The craft is in the key edges, the background not fighting the speaker, and commentary that reacts *while* the source plays.

## 1. Chroma Key Settings (start here, then tweak)

| Parameter | Starting value | If edges show green | If hair disappears |
| --- | --- | --- | --- |
| Key color | sample from lit part of screen, not shadow | re-sample 5% brighter area | - |
| Similarity / tolerance | 0.28-0.35 | +0.03-0.05 | -0.03 |
| Smooth / softness | 0.08-0.12 | +0.02 | +0.02 |
| Spill suppression | 0.55-0.75 | +0.1 | -0.1 |
| Shadow retention | 0 | ankle-height contact shadow as separate layer | - |

FFmpeg chroma key:

```bash
ffmpeg -i green.mp4 -i source.mp4 -filter_complex \
"[0:v]chromakey=0x00B140:0.32:0.10,despill=type=green:mix=0.6[keyed];\
 [1:v]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,boxblur=2:1,eq=brightness=-0.12[bgsrc];\
 [bgsrc][keyed]overlay=0:0:shortest=1" -c:a aac out.mp4
```

- Light the green screen with two lights at 45° left and right, subject 1.5-2 m from screen. Uneven green is the #1 cause of bad keys.
- Key on a **10-bit or high-bitrate 4:2:0** source; 4:2:0 footage keys *badly* on thin hair - prefer 4:2:2 if you can record ProRes/GPU screen recording.

## 2. Background Treatment

- Dim the source **12-20%** (`eq=brightness=-0.10`) and cut saturation by 10% so the speaker pops.
- If the source is bright/white, add a 40% black scrim behind the speaker's silhouette area or a 1.4 px vignette.
- If the speaker sits bottom-left, flip the source so its main action is in the top-right third.
- Add a 1-2 px `#E5B94C` accent line or a subtle drop shadow (offset 0/6, blur 14, alpha 0.45) to separate speaker from background.

## 3. Layout Zones (vertical 1080x1920)

| Zone | y range | Content |
| --- | --- | --- |
| Top | 6%-20% | Source clip title / "Part 3" |
| Upper-middle | 22%-50% | Source clip action (keep faces here) |
| Lower third | 55%-78% | Speaker keyed (chest up) |
| Bottom | 80%-100% | Platform UI - keep empty |

Common mistake: speaker covers 60% of the source. Keep the keyed speaker under 40% of frame area (chest-up), so the source still reads.

## 4. Commentary Pacing

- Cut the speaker on thought boundaries with the same rules as talking-head pacing, but **never cut while the source clip is mid-motion** unless you also cut the source.
- 3-beat loop: play source 4-6s -> pause/comment 3-5s -> resume source. Pause the source (freeze frame with 2% zoom and a 100% desaturate to 70%) at the moment you comment.
- On a "react" beat, let the source audio duck to -18 dB while the speaker talks.
- Keep the speaker's reactions *to* the source: point at it, freeze and circle an area (3-5 px circle, `#E5B94C`), or add a red X / check overlay.

## 5. Audio

- Source clip audio: -22 to -16 dB, high-pass at 80 Hz; duck under commentary via sidechain (`sidechaincompress=threshold=0.05:ratio=6:attack=10:release=250`).
- Speaker: -16 LUFS short-term, de-essed, 2:1 compression, presence +1.5 dB at 5 kHz.
- Master: -14 LUFS integrated, -1 dBTP.
- Add a whoosh/record-scratch only at freezes, not every sentence.

## 6. Captions and Emphasis

- Speaker captions 2-4 words per chunk, bottom `y = 70%-76%` (above the platform UI), 56-68 px bold, white on `#0B0B0D` pill at 70%.
- Source-clip on-screen text: keep source subtitles if legible; if not, re-caption and put them in the source zone at 40-48 px.
- Highlight the word being stressed in `#E5B94C`; max 1 per chunk.

## 7. Anti-Patterns

- Spill: green rim on hair/shoulders - fix with despill + light repositioning, not desaturation.
- Speaker covering the source's subject.
- Talking continuously over the source with no pause-and-react rhythm.
- Freezing the source without a visual cue - viewers think the video buffered.
- Loud green-screen artifacts: edges shaking frame-to-frame (lower similarity, add 1 px choke/erode).
- A comedy sound effect on every cut.

## 8. QA Checklist

1. Zoom to 200% on the hair/ear edge - no green fringe, no halo.
2. Background dimmed 12-20%, source action visible in upper half.
3. Speaker area <= 40% of the frame; no platform UI overlap.
4. Freeze frames have a visible cue and ducked source audio.
5. Loudness -14 LUFS, true peak <= -1 dBTP.
6. Source audio never louder than the commentary.
7. Every 30-45s there is at least one callout (circle, arrow, red X) pointing at something in the source.
