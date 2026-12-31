---
name: phonk-bass-drop-cut-timing
description: Times cuts to phonk/drift/house bass drops and cowbell hooks - BPM-to-frames math, drop detection, cut-on-cowbell patterns, speed-ramp sync, and sub-bass-safe mixing. Use for car edits, gym edits and phonk-style reels.
---
> **Global Taste Rule:** Always enforce root [AGENTS.md](../../../AGENTS.md) — anti-AI-slop, asymmetric human pacing, organic texture, zero template clichés.

# Phonk Bass-Drop Cut Timing

Phonk is built for editing: 130-170 BPM, hard cowbell hooks and a sub drop. The edit rides **the cowbell and the 808**, not a smooth beat. Cuts are hard, on the 1/4 or 1/8 note, and the drop gets the biggest visual.

## 1. BPM -> Frames Table (30 fps)

| BPM | 1 beat | 1/2 beat | 1/4 beat | 1/8 beat |
| --- | --- | --- | --- | --- |
| 130 | 13.85 f | 6.9 f | 3.5 f | 1.7 f |
| 140 | 12.86 f | 6.4 f | 3.2 f | 1.6 f |
| 150 | 12.0 f | 6.0 f | 3.0 f | 1.5 f |
| 160 | 11.25 f | 5.6 f | 2.8 f | 1.4 f |
| 170 | 10.59 f | 5.3 f | 2.6 f | 1.3 f |

At 60 fps double the frame counts for the same real durations. Work in **seconds** first then convert: `frames = seconds * fps`.

## 2. Finding Structure in the Track

- Tap-tempo or use a beat detector (`aubio tempo`, Reaper's tempo map, or count from a DAW grid) to confirm BPM.
- Listen for: intro (no drums), build (hats/snare rolls), **drop** (808 + cowbell), break (drums drop out), second drop.
- Mark the drop to the frame: `ffmpeg -i track.wav -af "silencedetect=noise=-30dB:d=0.1"` won't find it; better to look at the waveform and find the biggest transient after the build. Place a marker 2-3 frames before that transient so the cut lands on it.
- Use `ffmpeg -i in.mp4 -vf "showwavespic=s=1920x200:colors=white" -frames:v 1 wave.png` to visualize transients.

## 3. Cut Patterns

| Section | Cut rate | Visual treatment |
| --- | --- | --- |
| Intro | every bar (4 beats) | slow establishing, text hook |
| Build | every 1/2 beat, then 1/4 | shorten shots progressively; add shake |
| Pre-drop | riser 1-2s, 0.3s freeze/silence | freeze the last frame, dip to near-black |
| Drop bar 1 | cut on the 1st beat + every 1/4 | biggest shot, crash zoom, flash |
| Drop body | every 1/2 or 1/4 beat | alternate macro/detail/person |
| Break | 1 cut per 2 beats | hold a wide shot, let the sub ring |
| Second drop | 1/4 beat + 1/8 accents (cowbell) | fastest section, speed ramp |

Cowbell accent: on each cowbell hit (usually off-beat 1/8), add a 1-2 frame zoom punch (1.0 -> 1.08) or a 2-frame shake - not a full cut every cowbell (too frantic for 150 BPM at 1/8 = 1.5 frames).

## 4. Speed Ramps on the Drop

- Pre-drop: 100% -> 250% exit over 0.25s into the cut (visual "inhale").
- Drop frame: start at 150% -> 100% over 0.15s, or a 0.3s slow-mo to 40% on the hero moment then snap back on the next beat.
- Use frame blending/optical flow only during the slow phase; keep fast phases crisp.
- Sync: the speed curve's sharpest point lands 1-2 frames before the drop transient.

## 5. Sub-Bass-Safe Mixing

| Layer | Range | Level |
| --- | --- | --- |
| 808 sub | 30-70 Hz | music mix; do not add more |
| Kick | 50-100 Hz | - |
| Cowbell/hook | 800 Hz-4 kHz | the rhythm anchor |
| Impact SFX | 40-80 Hz sub + 200-500 Hz knock | peak -8 to -5 dBFS, duck music -4 dB |
| Dialogue/VO (if any) | 120 Hz-8 kHz | -16 LUFS, high-pass 100 Hz |

- High-pass game/engine/foley tracks at 80-100 Hz so they don't fight the 808.
- Mono the sub < 120 Hz (check phase; phone speakers lose it anyway - keep the "knock" 200-500 Hz audible).
- Master: -14 LUFS integrated (phonk edits often sit hot -13), true peak -1 dBTP; avoid clipping on the drop transient.

## 6. Anti-Patterns

- Cuts on the grid but not on the transient (looks "off" by 2-3 frames).
- Cutting on the 1/8 at 170 BPM without a frame-blend (strobing).
- Drop with the same energy visual as the build (no release).
- Speed ramp into the drop that ends late (ramp peak after the drop).
- Bass boosted with a limiter hammering everything (distortion, no punch).
- A 40s "phone edit" with no structure (just random clips on the grid).
- Using an uncleared remix in a monetized/brand video.

## 7. QA Checklist

1. BPM confirmed; drop timestamp marked to the frame.
2. Cut at the drop lands within 1 frame of the transient.
3. Build cuts progressively shorten (1/2 -> 1/4 beat).
4. Freeze/silence breath of 0.3-0.5s before the drop.
5. Cowbell accents = zoom/shake, not full cuts, at 1/8.
6. Sub < 120 Hz mono; foley high-passed at 80-100 Hz.
7. Master -14 LUFS, -1 dBTP, no clipping at the drop.
8. Play on phone speaker: the cowbell rhythm and mid knock are audible.
