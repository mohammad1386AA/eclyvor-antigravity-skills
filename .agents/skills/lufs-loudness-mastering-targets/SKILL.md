---
name: lufs-loudness-mastering-targets
description: Loudness mastering targets per platform and format - LUFS integrated, true peak, LRA, short-term vs momentary, two-pass loudnorm in FFmpeg, ebur128 verification and fixing over/under-loud masters. Use before every delivery.
---

# LUFS Loudness Mastering Targets

Platforms normalize *down* but rarely normalize up. If your master is too quiet, it plays quiet; if too loud, it gets turned down and you lose dynamics. Hit the target, keep true peak <= -1 dBTP.

## 1. Target Table

| Delivery | Integrated LUFS | True Peak | LRA (guidance) |
| --- | --- | --- | --- |
| TikTok / Reels / Shorts (social) | **-14** (±1) | -1.0 dBTP | 5-10 |
| YouTube (long form) | **-14** | -1.0 dBTP | 6-12 |
| Spotify / Apple Music | -14 | -1.0 dBTP | 5-10 |
| Podcast (stereo) | **-16** | -1.0 dBTP | 5-10 |
| Podcast (mono) | -19 to -16 | -1.0 dBTP | 5-10 |
| Broadcast EBU R128 | **-23** | -1.0 dBTP (-2 for some) | 5-15 |
| Broadcast ATSC A/85 | -24 LKFS | -2 dBTP | - |
| Trailer / cinematic web | -16 to -14 | -1.0 dBTP | 8-14 |
| Corporate / e-learning VO | -16 to -14 | -1.0 dBTP | 5-8 |

- **True peak**: some encoders overshoot after lossy compression (AAC/Opus add ~0.5-1 dB), so target **-1.0 dBTP** (delivered file) and **-1.5 dBTP** in the master before encoding for safety on hot content.
- LRA (loudness range) tells you about dynamics: LRA under 4 = over-compressed; over 14 in dialogue content = too jumpy.

## 2. Measure (always on the final file)

```bash
ffmpeg -hide_banner -i final.mp4 -af "ebur128=peak=true" -f null - 2>&1 | tail -24
```
Summary output to read:
- `I:` integrated LUFS (target)
- `LRA:` loudness range
- `True peak: Peak: -1.2 dBFS` (must be <= -1.0)
- `Sample peak:` should not hit 0.0 dBFS

Or via `loudnorm` JSON:
```bash
ffmpeg -i final.mp4 -af loudnorm=print_format=json -f null - 2>&1 | tail -14
```
Returns `input_i`, `input_tp`, `input_lra`, `input_thresh`, `target_offset`.

## 3. Two-Pass loudnorm (recommended, accurate)

```bash
# Pass 1: measure
ffmpeg -i master.wav -af "loudnorm=I=-14:TP=-1.0:LRA=11:print_format=json" -f null - 2>&1 | tail -14
# copy measured_I, measured_TP, measured_LRA, measured_thresh, target_offset
# Pass 2: apply linear
ffmpeg -i master.wav -af "loudnorm=I=-14:TP=-1.0:LRA=11:measured_I=-19.2:measured_TP=-2.1:measured_LRA=7.4:measured_thresh=-29.6:offset=0.3:linear=true:print_format=summary" -ar 48000 -c:a pcm_s24le out.wav
```
- `linear=true` preserves the dynamics (gain-only) when the source range allows; if loudnorm decides it can't, it falls back to dynamic mode (pumps). Check the summary line `Normalization Type: Linear` vs `Dynamic`.
- If dynamic mode kicks in on a dialogue video, lower the target by 0.5-1 LU or fix the dynamics with a gentle limiter + manual gain instead.
- Always re-measure the encoded deliverable; AAC encoding can shift LUFS by ±0.3 and raise true peak.

## 4. Manual Mastering Chain for Voice-led Video

```
1. Dialogue bus: HPF 90 Hz, EQ, compression 2-3:1, de-esser -> -16 LUFS short-term
2. Music bus: ducked under voice -> -28 to -26 LUFS during speech
3. SFX bus: peaks controlled
4. Sum -> master limiter (attack 5-10 ms, release 100-200 ms, ceiling -1.2 dBTP)
5. Gain stage: master fader so integrated = target (use a LUFS meter)
6. Encode -> re-measure -> adjust gain ±0.5 dB if needed
```

- A limiter should rarely reduce more than 3-4 dB on peaks; if it does, the mix balance is wrong.
- Avoid stacking two limiters on the master (overshoot + pumping).
- Don't normalize to "peak 0 dB" - that's not loudness.

## 5. Fixing Common Problems

| Problem | Cause | Fix |
| --- | --- | --- |
| Integrated -18 LUFS (too quiet) | no mastering | loudnorm two-pass to -14, or +4 dB gain + limiter |
| True peak +0.8 (clipping after AAC) | master at -0.1 dBTP | lower ceiling to -1.5 dBTP before encode, re-measure |
| LRA 2.5 (flat, crushed) | over-compression | re-mix with less bus compression; target LRA 5-10 |
| LRA 16 (jumpy) | inconsistent VO levels | normalize each segment to -16 LUFS short-term, then ride gain |
| Dynamic loudnorm pumping | targets too hot for the source | lower target 0.5-1 LU or pre-limit gently |
| Intro loud, speech quiet | music vs voice imbalance | duck music (see sidechain skill); normalize voice bus |
| Mono measures 3 LU lower than stereo | channel summing | measure in the delivered channel layout (mono target -16 to -19) |

## 6. Short-Term vs Integrated

- **Integrated** (whole program) is the delivery target.
- **Short-term** (3s window) is used to balance segments: keep dialogue scenes within ±1.5 LU of each other.
- **Momentary** (400 ms) is for transient checks (peaks and sudden jumps).
- If a scene reads -20 LUFS short-term while the target is -14, fix the balance there, not by pushing the master limiter.

## 7. Anti-Patterns

- Mastering to "0 dB peak" instead of a LUFS target.
- Measuring loudness on the edit timeline instead of the encoded deliverable.
- One loudnorm pass only (it guesses and can be off by 1-2 LU).
- loudnorm dynamic mode on a dialogue film (pumping, dialogue shifting).
- Target -14 for a podcast (feels loud/fatiguing) or -23 for social (plays too quiet).
- Pushing music up to "feel energetic" then limiting the voice - clarity dies.
- Forgetting true peak after AAC/MP3 encoding (the delivered file clips even if the WAV didn't).
- Ignoring mono compatibility: phone speakers sum to mono; check loudness and balance in mono too.

## 8. QA Checklist

1. Target table matched to delivery (social -14, podcast -16, broadcast -23, EBU).
2. Two-pass loudnorm or manual gain + limiter to the target.
3. Measured on the **final encoded file**: I ±1 LU, TP <= -1.0 dBTP.
4. LRA sane (5-12 for dialogue/video; not < 4).
5. Normalization type Linear (loudnorm) or limiter reducing <= 3-4 dB.
6. Dialogue short-term within ±1.5 LU across scenes.
7. Mono fold-down check: voice still clear, no level jump.
8. Values recorded in the delivery notes (`I=-14.2 LUFS, TP=-1.1 dBTP, LRA=7.3`).
