---
name: podcast-voice-broadcast-chain
description: Builds a broadcast-quality voice chain for podcasts and YouTube - gate/expander, EQ curve, compressor settings, de-esser, saturation, parallel compression and loudness to -16 LUFS. Includes FFmpeg filter chain and DAW parameter values.
---

# Podcast Voice Broadcast Chain

The "radio voice" is a **fixed chain**: clean → HPF → EQ → compressor → de-esser → (optional saturator) → limiter → loudness. Consistency matters more than magic plugins: every episode, same chain, same target.

## 1. The Chain (in order)

| # | Stage | Settings (starting point) | Purpose |
| --- | --- | --- | --- |
| 1 | Cleanup | De-hum 50/60 Hz notches, de-noise <= 10 dB | remove room problems |
| 2 | High-pass | 80-100 Hz, 12-18 dB/oct (male 80, female 100) | remove rumble/plosive energy |
| 3 | EQ subtractive | -2 to -4 dB @ 250-350 Hz (Q 1.5-2), -2 dB @ 450 Hz (box) | remove mud |
| 4 | EQ additive | +1.5 to +2.5 dB @ 3-6 kHz (presence), +1-2 dB shelf @ 10 kHz | clarity/air |
| 5 | Compressor | threshold -20 to -16 dBFS, ratio 3:1, attack 8-15 ms, release 120-200 ms, knee 4-6 dB, auto makeup | even dynamics |
| 6 | Second comp (optional) | ratio 2:1, threshold -12 dBFS, attack 3 ms, release 100 ms | glue (2-3 dB GR) |
| 7 | De-esser | 5-9 kHz band, threshold -22 to -18 dBFS, range -4 to -6 dB | tame sibilance |
| 8 | Saturation (optional) | -18 dBFS drive, tape/tube, 10-20% mix | warmth/harmonics |
| 9 | Limiter | ceiling -1.2 dBTP, release 100-200 ms | catch peaks |
| 10 | Loudness | two-pass loudnorm to **-16 LUFS** integrated (stereo) / LRA 7-10 | delivery |

Gain staging: aim for input peaks around -12 to -6 dBFS before the compressor; compressor doing 3-6 dB of gain reduction on the loudest words; limiter doing <= 2 dB.

## 2. EQ Curve (typical male voice)

| Frequency | Action | Why |
| --- | --- | --- |
| 60-90 Hz | HPF 12-18 dB/oct | rumble, handling noise |
| 100-200 Hz | +1 to +2 dB shelf (optional, male) | warmth/body |
| 250-350 Hz | -2 to -4 dB Q 1.5 | mud |
| 400-600 Hz | -1 to -2 dB (if nasal/boxy) | boxiness |
| 2.5-4 kHz | -1 to -2 dB Q 3 (if harsh) | harshness (depends on mic) |
| 3-6 kHz | +1.5 to +2.5 dB Q 1 | presence, intelligibility |
| 6-9 kHz | de-esser handles | sibilance |
| 10-12 kHz | +1 to +2 dB shelf | air |

Female voices: HPF 100-120 Hz, presence 4-7 kHz, less low shelf. Dial it per voice; never eq blind.

## 3. FFmpeg Filter Chain (podcast render)

```bash
ffmpeg -i raw.wav -af "\
highpass=f=90:poles=2,\
bandreject=f=50:width_type=h:w=2,bandreject=f=100:width_type=h:w=2,\
afftdn=nf=-30:nr=8,\
equalizer=f=300:t=q:w=1.5:g=-3,\
equalizer=f=450:t=q:w=2:g=-1.5,\
equalizer=f=4000:t=q:w=1.0:g=2,\
highshelf=f=10000:g=1.5,\
acompressor=threshold=-18dB:ratio=3:attack=10:release=150:knee=5:makeup=2,\
deesser=i=0.4,\
alimiter=limit=0.87:attack=5:release=120,\
loudnorm=I=-16:TP=-1.0:LRA=9" -ar 48000 -c:a pcm_s24le podcast_ep01.wav
```
- `alimiter=limit=0.87` ≈ -1.2 dBFS.
- For a 2-pass final, replace the loudnorm here with the two-pass measured values.
- Multi-voice podcast: process each speaker's track separately, then sum to a bus with light compression 2:1 and a limiter.

## 4. Room and Mic Hygiene (before any plugin)

- Mic 10-15 cm off-axis, pop filter, soft-furnished room; record at -18 dBFS average, peaks -6 dBFS (24-bit).
- Avoid corners; hidden blankets behind/around the speaker; turn off AC/fridges.
- Get one clean room-tone take for noise profiles and for filling silences.
- Double-check: headphones for monitoring (avoid feedback), record a backup track.

## 5. Loudness and Delivery

- Stereo target **-16 LUFS integrated**, TP -1.0 dBTP, LRA 7-10.
- Mono file (if delivering mono): -19 to -16 LUFS; decide once per show.
- YouTube video version: -14 LUFS (same master, +2 dB or separate loudnorm).
- Delivery format: WAV 48 kHz 24-bit master + MP3 192-320 kbps for distribution.

## 6. Anti-Patterns

- Compressor before EQ cuts (mud gets compressed into the voice).
- Too much de-noise/gate ("radio silence" between words feels unnatural).
- High-pass at 150 Hz (thin, telephone voice).
- Presence boost at 8-10 kHz (harsh sibilance).
- Stacking 3 compressors to "make it loud" (pumping, squashed).
- Different chain/EQ every episode (listeners hear inconsistency).
- Recording in a reverb-y room and trying to fix it with EQ (use de-reverb + acoustic treatment).
- Monitoring on laptop speakers only.
- Ignoring room tone under edits (digital silence between sentences).

## 7. QA Checklist

1. Raw recorded at -18 dBFS average, peaks <= -6 dBFS, 24-bit, 48 kHz.
2. Chain order: cleanup -> HPF -> EQ -> comp -> de-ess -> (sat) -> limiter -> loudness.
3. Compressor gain reduction 3-6 dB on peaks, attack 8-15 ms, release 120-200 ms.
4. De-esser only on sibilants; no lisping.
5. HPF 80-100 Hz; mud cut at 250-350 Hz; presence +1.5-2.5 dB at 3-6 kHz.
6. Final measured: -16 LUFS (stereo), TP <= -1.0 dBTP, LRA 7-10.
7. Room tone continuous; no gate pumping; no digital silence between sentences.
8. A/B with raw at matched loudness: clearer, not just louder.
