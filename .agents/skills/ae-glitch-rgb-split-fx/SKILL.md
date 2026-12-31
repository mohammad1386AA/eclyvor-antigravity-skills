---
name: ae-glitch-rgb-split-fx
description: Builds controlled glitch and RGB-split effects in After Effects - channel offset, strip displacement, scanlines, noise, datamosh-style block shifts and hit-timed glitch bursts. Includes timing rules so glitches punctuate instead of overwhelming.
---

# AE Glitch & RGB-Split FX

A glitch is a **punctuation mark**, not a background. Use it for 0.15-0.5s on beats, drops, cut transitions, or title reveals - then return to clean. Every effect below is built from native AE tools (no plugins needed).

## 1. RGB Split (chromatic aberration)

- Duplicate the layer 2x -> set top copy `Screen` blend with `Fill` red `#FF0000`, bottom `Screen` with `Fill` cyan `#00FFFF`; offset X by ±4-12 px and Y by ±0-4 px.
- Faster: `Shift Channels` + `Set Channels` (use one layer: `Effect > Stylize > CC Light Sweep`? no). Cleanest native: `Effect > Distort > Optics Compensation`? Not for RGB.
- Best native: add `Effect > Channel Combiner`? No - use the **VR Digital Glitch** effect on an adjustment layer: raise `Color Distortion` and `Displacement` for RGB split.
- Or use the **Fast Box Blur** + blend method: duplicate, `Adv. Blend` with `Red`/`Cyan` channels isolated via `Set Channels` (set `Take Alpha` etc.).

Simple and controllable: on the layer apply `Effect > Distort > Offset` on two duplicated copies (red/screen & cyan/screen) and keyframe the X offset 0 -> 14 -> 0 over 4-8 frames.

## 2. Strip Displacement (the classic glitch)

1. Add an adjustment layer above the footage.
2. Apply `Effect > Transition > Block Dissolve`? No - do this: `Effect > Distort > Displacement Map` driven by a `Fractal Noise` (type: Turbulent Basic, contrast 200, brightness 0) with `Evolution` keyframed in jumps (hold keyframes).
3. Max Horizontal Displacement 40-80, Max Vertical 6-16; this creates horizontal torn strips.
4. For discrete "slices": use `Effect > Stylize > CC Glass`? No - do this: mask the effect to horizontal bands with 3-4 thin rectangular masks (height 4-24 px) and animate the noise seed.

## 3. Datamosh / Block Shift (optional)

- Create 4-8 thin solid strips clipped to the layer; keyframe their `Position X` by ±20-120 px with **hold keyframes** for 1-3 frames, alternating directions.
- Add a small `Mosaic` (10-40 px) on 1-2 frames during the burst.

## 4. Signal Noise and Scanlines (light touch)

| Effect | Settings | What it adds |
| --- | --- | --- |
| Noise (H&V) | 4-8%, uniform, unclipped | Analog grit |
| Grid | 2-3 px line, opacity 8-15% | Scanlines |
| Fast Box Blur | 1-2 px horizontal | VHS softness |
| Brightness flicker | ±3-6% on hold keys | Tape instability |
| CC Light Sweep | 20-40% width, 2-frame pass | Signal roll |

Never stack all five at once. Pick 2.

## 5. Timing Rules (the part that matters)

- Burst duration: **4-12 frames** (0.13-0.4s at 30 fps). One major burst per 4-6s max.
- On a beat: place the burst so the *clean* frame lands on the beat after it.
- Build up before a drop: 1-2-1-3-2 frame pulses of increasing offset over 12-16 frames, then a clean hit.
- Exit clean: finish with 1 frame at zero offset so the eye resets.
- Toggle the effect on an adjustment layer with an opacity expression stepping 0/100 using `Math.round` on a slider - hold keyframes are simplest.

## 6. Glitch as a Title Reveal

- Text layer: 3 duplicates with ±8 px X offsets (red/cyan/white), animate offsets 24 -> 12 -> 0 -> 3 -> 0 over 12 frames with hold keys.
- Clip a 2-3 frame horizontal strip slice that jumps 40 px; add `Noise` 6% on the text for the first 6 frames only.
- End state must be sharp and clean (the contrast is what makes it look intentional).

## 7. Sound Pairing

- Digital glitch SFX: 80-300 ms bitcrush/stutter, noise burst, pitch-down stutter (repeat 40-80 ms slice 2-4x), peak -10 to -6 dBFS.
- Duck the music -6 dB for the burst duration.
- On beat drops: no sound glitch, let the drop carry it.

## 8. Anti-Patterns

- Glitch running for the entire video (viewer fatigue, unreadable).
- RGB split of 40+ px (subject becomes a rainbow blob).
- Full-frame `Noise` at 30% (just looks low quality).
- Glitches every second on a comedy edit (destroys punchlines).
- Applying the glitch to the UI/text so it kills legibility.
- Using the same "RGB split + shake" preset for every transition.
- 4 different effect types on one burst.

## 9. QA Checklist

1. Burst lengths 4-12 frames; clean frame right after.
2. Max RGB offset 16-20 px (only on extreme hits), typical 4-12 px.
3. Only 2 texture layers (noise/scanlines) stacked.
4. Glitch count <= 1 per 4-6s.
5. Clean sharp end state; the subject is legible after the burst.
6. Timing synced to the beat/SFX; music ducked.
7. Effect bypass (solo off) comparison stills saved for review.
8. No glitch on the CTA/end card text.
