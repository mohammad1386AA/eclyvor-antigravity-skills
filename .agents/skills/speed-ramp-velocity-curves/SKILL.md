---
name: speed-ramp-velocity-curves
description: Builds smooth speed ramps (slow-mo to real-time to fast) with velocity curves in Premiere/After Effects, FFmpeg time-remap curves, and CapCut curve presets - exact keyframe maps, frame-interpolation rules and audio handling. Use for cinematic transitions, beat drops and stylized montage.
---

# Speed-Ramp Velocity Curves

A speed ramp is a **velocity graph**, not a set of straight-line clips. The viewer feels acceleration; you control it with three design points: the slow zone, the ramp-in curve, and the snap-out.

## 1. Curve Presets (speed multiplier over time)

| Preset | Shape | Use |
| --- | --- | --- |
| Hill (fast-slow-fast) | 100% -> 25% (hold 0.6-1.2s) -> 100% | Hero reveal, impact moment |
| Cliff | 100% -> 15% for 0.5s -> 400% for 0.3s | Beat drop, whip |
| Ramp up only | 100% -> 300% over 0.4s | Transition energy |
| Step down | 100% -> 50% -> 25% (2 keys) | Dramatic zoom-in on detail |
| Jumping | 300% (0.25s) -> 100% (hold) -> 500% (0.2s) | Travel montage |

Curve easing: use **bezier handles** (ease-out on the slowdown, ease-in on the speed-up), never linear keys - linear velocity changes look mechanical.

## 2. Keyframe Anatomy (30 fps timeline, 2.0s ramp)

| Time | Speed | Curve handle |
| --- | --- | --- |
| 0.0s | 100% | flat |
| 0.30s | 30% | ease-out (fast decay, 65% influence) |
| 0.90s | 25% | flat hold |
| 1.25s | 25% | flat |
| 1.55s | 150% | ease-in (80% influence) |
| 1.90s | 100% | flat |

In Premiere Pro: right-click the clip -> Speed/Duration -> Ripple Edit on + Time Remapping -> Velocity -> drag the key up = faster. In After Effects: `Time Remapping` -> `Keyframe Assistant > Easy Ease` on each key, then the Graph Editor for the handles.

## 3. What Footage Can Take a Slow-Mo

| Source fps | Slowest clean speed | Notes |
| --- | --- | --- |
| 24/30 fps | 50% (30p -> 60p timeline) | lower than 50% starts stuttering |
| 60 fps | 25-50% | ideal for 30 fps output |
| 120 fps | 20-25% | 1/4 speed clean |
| 240 fps | 10% | true slow-mo |

If the source doesn't have the frames: interpolate with `minterpolate` (motion-compensated) or `optical flow` (Premiere "Time Interpolation: Optical Flow") - expect artifacts on hands, edges and fast movement. Mask or avoid those regions in slow-mo.

```bash
# 2s ramp: 100% -> 25% (0.3-0.9s) hold -> 150% -> 100%, 30fps output
ffmpeg -i in60.mp4 -filter_complex \
"setpts='PTS/ (1 + 0*(PTS<T0))' " -c:v libx264 ramptest.mp4
```
FFmpeg's time-remap is genptsd; for real velocity curves use `setpts` with piecewise `if` expressions on `T` or do the ramp in a NLE; FFmpeg is best for a single constant-speed segment:

```bash
# constant 25% slow segment of frames 0-120 at 60fps -> 30fps out
ffmpeg -i in.mp4 -vf "trim=start_frame=0:end_frame=120,setpts=PTS*4,fps=30,minterpolate=fps=30:mi_mode=mci:mc_mode=aobmc:vsbmode=0" -c:a copy slow.mp4
```

## 4. Audio Through a Ramp

- Audio is normally **not** ramped with the video (pitch would warble). Cut the audio at the ramp-in, play a riser (0.6-1.0s) and a whoosh at the fastest point, then re-sync the dialogue/ambient at the exit key.
- If the ramp covers a beat drop: cut music so the drop lands exactly on the frame the speed hits 100% again.
- For slow-mo dialogue, lower it -8 dB and add a low-pass at 2 kHz; or better, drop the dialogue entirely.
- End of the ramp: a 2-4 frame blurred whip/zoom hides the speed snap.

## 5. Frame Blending and Shutter

- Turn on frame blending (or optical flow) for slow zones below 50%; turn it off for the fast zones (blending smears motion).
- Match shutter: source shot at 1/120 or faster looks crisper in slow-mo; 1/48 gives softer motion blur that hides interpolation artifacts.
- 180° shutter rule: 30 fps -> 1/60; 60 fps -> 1/120; 120 fps -> 1/240.

## 6. Beat-Locked Ramp Placement

1. Find the BPM: `BPM = 60 / beat_length_seconds`. At 120 BPM a beat = 0.5s = 15 frames at 30 fps.
2. Place the slow zone over the 2 beats before the drop; speed back to 100% on the drop frame.
3. The fastest point of the curve lands 2-3 frames before the drop so the eye catches the reveal frame.

## 7. Anti-Patterns

- Ramps on every clip (nausea, nothing feels special).
- Linear speed keys (the acceleration looks like a glitch).
- Slowing 30p footage to 10% (judders at 3 fps and smooths into mush).
- Audio pitched down with the video (sounds like a broken tape).
- Ramping on a static shot - no motion to ramp, looks like a zoom error.
- Speed-ramping dialogue.
- Leaving the ramp's audio-ish "scrub" sound in.

## 8. QA Checklist

1. Slowest speed <= source fps / output fps (e.g. 60p -> 20-25% at 30p output is clean).
2. Curve keys eased (bezier/optical), none linear.
3. Frame blending on for slow zones, off for fast.
4. Audio re-synced after the ramp; no pitched dialogue.
5. Ramp ends on the beat frame; fast point 2-3 frames before the drop.
6. No interpolation artifacts on hands/faces (check zoomed at 100%).
7. Max 1-2 ramps per 30s short.
