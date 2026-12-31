---
name: risers-impacts-whoosh-sync
description: Designs and syncs risers, impacts, whooshes and reverse hits in video edits - build-from-noise recipes, timing offsets (lead frames), frequency ranges, level hierarchy and exact placement on beat/drop cards. Use for trailers, hype edits, product reveals and transitions.
---

# Risers, Impacts & Whoosh Sync

Transition sound design is **timing math**: a riser ends where the drop begins, an impact hits where the cut lands, a whoosh peaks where the motion peaks. Get the frame offsets right and any edit feels expensive.

## 1. Frame-Offset Cheat Sheet (30 fps)

| Sound | Starts | Peaks | Ends | Placement |
| --- | --- | --- | --- | --- |
| Riser (1-2s) | drop - 1.5 to 2.0s | drop - 2 to 0 frames | cut at 0 | ends exactly on the cut/drop |
| Riser (0.5-1s) | drop - 0.5 to 1.0s | drop - 2 frames | cut at 0 | fast build |
| Reverse cymbal (0.4-1.5s) | drop - duration | drop - 1 frame | cut | short pre-hit |
| Impact / sub boom | cut frame 0 (or -1) | 0 to +2 | 0.4-1.2s tail | on the cut |
| Whoosh (150-300 ms) | motion start | motion peak (2-3 frames before cut) | cut + 2-4 frames | transition |
| Tape stop | cut - 2 frames | - | cut | into a freeze |
| Sub drop (pitch down) | cut frame | 0 | 0.5-1.5s | after the drop |

Rule of thumb: **riser ends on the cut, impact starts on the cut, whoosh peaks 2-3 frames before the cut.**

## 2. Build Your Own (no downloads)

**Riser from noise (Audition/Reaper/Audacity or FFmpeg + Python):**
- White noise 4-8s, band-pass sweep 200 Hz -> 8 kHz (log), resonance Q 1-2.
- Volume envelope rising exponentially (last 300 ms = -3 dB to 0 dB), then a 2-4 ms fade at the cut.
- Add a 1-2 semitone pitch rise (e.g. +0% -> +15%) for tension.
- Layer a rising sine sweep 80 -> 600 Hz at -12 dB for "lift".

**Sub impact:**
- Sine 60 Hz -> 35 Hz pitch drop over 0.3-0.6s, exponential decay (decay 0.4-1.0s), click layer: 2-4 kHz noise burst 10-25 ms at -8 dB.
- Waveshaper saturation (drive 20-40%) adds harmonics so small speakers hear it.

**Whoosh:**
- Pink/white noise 150-300 ms, band-pass sweep 500 Hz -> 5 kHz -> 2 kHz, amplitude bell curve, a 20-40 ms attack and 80-120 ms decay.
- Stereo widening: slightly different filter timing L/R (2-4 ms).

FFmpeg quick whoosh:
```bash
ffmpeg -f lavfi -i "anoisesrc=color=pink:duration=0.25:amplitude=0.6" \
  -af "highpass=f=300,lowpass=f=6000,afade=t=in:st=0:d=0.08,afade=t=out:st=0.13:d=0.12,volume=6dB" -ar 48000 whoosh.wav
```

## 3. Frequency and Level Map

| Layer | Frequency range | Peak level (dBFS) | Relative to dialogue |
| --- | --- | --- | --- |
| Sub impact | 35-80 Hz | -6 to -3 | -4 to -8 dB under voice? (duck the voice by 1-2 dB at the hit) |
| Mid impact/crack | 300 Hz-4 kHz | -8 to -5 | below voice |
| Air/riser | 500 Hz-8 kHz | -10 to -6 | under dialogue if it overlaps |
| Whoosh | 400 Hz-5 kHz | -12 to -8 | never over a spoken word |
| Reverse cymbal | 2-10 kHz | -14 to -10 | - |

- High-pass non-bass elements at 100-150 Hz so they don't fight the sub.
- Cut the sub layer entirely for phone-speaker-only content (below 150 Hz is inaudible on phones; keep a mid "knock" 200-500 Hz).

## 4. Drop Card Choreography (product reveal / title slam)

```
t = -1.6s  riser starts (rising)
t = -0.25s reverse cymbal starts / riser at -3 dB
t = -0.05s music ducks -6 dB, riser peaks
t =  0.00s CUT to hero, impact hits (sub + crack), music drop begins
t = +0.10s tail/reverb opens, whoosh exits
t = +0.50s music full
```
- Add a 30-60 ms "breath" of silence before the impact for extra punch (drop the music to -12 dB for 2-3 frames).
- Make sure the impact and the visual cut are frame-accurate (`-ss`/frame stepping).

## 5. Mixing Rules

- Duck music **-4 to -8 dB** for 150-400 ms around the impact (keyframe or sidechain).
- Duck dialogue **-1 to -2 dB** for 80-150 ms if the impact overlaps speech (or better, move the impact to a gap).
- Bus: sum all SFX, then a limiter at -1 dBTP on the master; check the SFX bus peak <= -3 dBFS before master.
- Mono-compatibility: sub frequencies should be mono (< 120 Hz); check on a mono playback.
- Reverb: a short plate (0.5-1.2s) on impacts glues them into the scene; don't reverb the sub layer.

## 6. Anti-Patterns

- Riser that ends 0.3s before the cut (energy leaks out).
- Impact landing 4+ frames late (feels like a lag).
- Whoosh on every cut (fatigue, and it hides the edit's rhythm).
- Sub impact at -1 dBFS (clips the master; 35-60 Hz eats headroom).
- All layers at full volume (no hierarchy; it's a wall of noise).
- Pitch-up riser that keeps rising after the cut.
- Using a 10-second "cinematic trailer hit" on a 15s reel.
- Reverb on the sub layer (muddy low end).
- SFX with a 200 ms silence at the start from a sloppy download (always trim).

## 7. QA Checklist

1. Riser ends on the cut frame (±1); impact starts on the cut (0 to -1 frame).
2. Whoosh peak 2-3 frames before the cut.
3. Sub layer mono, 35-80 Hz, peak -6 to -3 dBFS.
4. Music ducked -4 to -8 dB around the impact; dialogue not masked.
5. SFX bus peak <= -3 dBFS before the master limiter; master <= -1 dBTP.
6. 30-60 ms breath of silence before the hit (optional but effective).
7. Checked on a phone speaker (mid "knock" present, not just sub).
8. Riser/whoosh count <= 1 per 2-3s of edit; no whoosh on hard cuts without motion.
