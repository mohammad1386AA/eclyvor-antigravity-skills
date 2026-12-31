---
name: dialogue-cleanup-de-reverb
description: Cleans location dialogue to sound like a studio - high-pass, de-hum, de-ess, de-noise, de-reverb workflow with FFmpeg/Resolve/Audition settings and order of operations. Use when a recording has echo, hiss, hum, mouth clicks or sibilance.
---

# Dialogue Cleanup & De-Reverb

Clean dialogue is **order-dependent**: fix DC/hum first, then noise, then resonance, then reverb, then dynamics/EQ. Each step reveals the next problem. Always work on a copy and A/B against the original.

## 1. Order of Operations

```
1. Analyze (spectrum + waveform)        6. De-reverb / echo reduction
2. High-pass 80-100 Hz                  7. EQ (corrective then tonal)
3. De-hum (50/60 Hz + harmonics)        8. Compression (2:1-4:1, gentle)
4. De-noise (hiss/room)                 9. De-esser (after compression)
5. De-crackle / click, mouth clicks    10. Presence/exciter + limiter
```

Why this order: de-hum before de-noise (noise reduction can mistake hum for voice); de-reverb before compression (compression raises the reverb tail); de-ess after compression (compression makes sibilance louder).

## 2. Analyzer Checks

- Spectrum (Audition/Reaper/iZotope): look for 50/60 Hz hum + harmonics (100/120/150/180 Hz), a 2-4 kHz harshness bump, a 6-9 kHz sibilance spike, a low shelf boost in male voices (100-200 Hz).
- Listen for: broadband hiss (flat elevation > 4 kHz), room ring/echo (single-word "slap"), HVAC rumble (< 100 Hz), computer fan whine (~300-800 Hz tonal).

## 3. FFmpeg Chain (fast, decent)

```bash
ffmpeg -i dialog.wav -af "\
highpass=f=90:poles=2,\
bandreject=f=50:width_type=h:w=2,bandreject=f=100:width_type=h:w=2,bandreject=f=150:width_type=h:w=2,\
afftdn=nf=-28:tn=1,\
equalizer=f=250:t=q:w=1.2:g=-2,\
equalizer=f=3200:t=q:w=1.0:g=1.5,\
acompressor=threshold=-18dB:ratio=3:attack=8:release=180:makeup=2,\
deesser=i=0.4:m=0.5:f=0.5:s=o,\
loudnorm=I=-16:TP=-1.0:LRA=7" -ar 48000 out.wav
```

| Filter | Notes |
| --- | --- |
| `highpass=f=90:poles=2` | male 80-90 Hz, female 100-120 Hz; 24 dB/oct (`poles=2` = 12 dB/oct per pole? use two highpass chained for steeper) |
| `bandreject` at 50/100/150 | only if hum present; narrow (width 2 Hz) notches |
| `afftdn=nf=-28:tn=1` | FFT denoise; nf (noise floor) -25 to -35 dB. Stronger = artifacts. `tn=1` track noise |
| `anlmdn=s=0.0005` | alternative for broadband noise (slower) |
| `equalizer` | corrective cuts Q 1-3; broad warmth/sheen boosts |
| `acompressor` | threshold -18 to -12 dB, ratio 2-4, attack 5-15 ms, release 100-250 ms |
| `deesser` | `i` intensity 0.3-0.6, `m` mode? see `ffmpeg -h filter=deesser` |
| `loudnorm` | final: -16 LUFS voice (or -14 social) |

De-reverb is not in FFmpeg's default filters: use `afir`/`anlmdn` for noise only; for real de-reverb use Resolve's `Dialogue Processor`? (Resolve Fairlight `De-Reverberate`), Audition's `DeReverb`, or the free Reaper `ReaFIR` with "Subtract" mode.

## 4. De-Reverb Methods

| Tool | Setting | Notes |
| --- | --- | --- |
| Adobe Audition | `DeReverb` amount 30-70%, "Decay time" match the room | Iterative, A/B |
| Reaper ReaFIR | Mode: Subtract, Automatically build noise profile from a reverb-only tail | Free, very effective |
| DaVinci Fairlight | `De-Reverb` (Fairlight/Audio FX) | Medium quality; use 3-6 dB reduction |
| iZotope RX Dialogue De-reverb (if licensed) | Reduction 3-8 dB | Best |
| FFmpeg | none reliable | avoid over-claiming |

- De-reverb <= 60%: beyond that the voice sounds gated/watery.
- Extract a noise profile from a **reverb-only tail** (between words), not from speech.
- After de-reverb, the tail gets shorter: check for "hollow" artifacts on plosives.

## 5. De-Noise / De-Hum Details

- De-hum: 50 Hz (Europe/Iran) or 60 Hz (US) + 2-3 harmonics; narrow notch Q 20-40 (Audition: notch width 1-2 Hz). Don't cut 100 Hz wide (removes voice body).
- De-noise: capture profile from 1-2s of room only; reduction 6-12 dB max (more = robotic underwater). `afftdn=nr=12:nf=-30` style.
- Mouth clicks: iZotope RX De-click or manual clip removal at 1-3 ms; FFmpeg can't do this cleanly.
- Plosives: high-pass at 90 Hz + a manual gain dip (-3 to -6 dB) on the 0.1s burst.

## 6. EQ and Tone

- Cut: mud 250-300 Hz (-2 to -4 dB), boxiness 400-500 Hz (-2 dB), harshness 2.5-4 kHz (-2 to -3 dB if needed).
- Add: warmth 100-200 Hz (+1 to +2 dB male), presence 3-6 kHz (+1 to +2 dB), air 10 kHz shelf (+1 to +2 dB).
- Always cut more than you boost; use Q 1-2 for tone, Q 3-6 for problems.
- De-ess at 5-9 kHz, threshold so only the loudest sibilants trigger.

## 7. Anti-Patterns

- Applying de-noise 20 dB+ (underwater/robotic artifacts).
- De-hum notch too wide (kills body).
- Compression before de-reverb (amplifies the reverb).
- De-essing before compression (compression re-introduces sibilance).
- Noise reduction on a clean recording (adds artifacts for nothing).
- No A/B check with the original (it's easy to over-process).
- Using one preset for every voice (male/female/room differ).
- Boosting 2-5 kHz heavily to "add clarity" (harsh on phone speakers).

## 8. QA Checklist

1. Chain order: HPF -> de-hum -> de-noise -> EQ -> de-reverb -> compression -> de-esser -> loudness.
2. A/B at matched loudness (the processed file must not just sound louder).
3. Hiss: no "shh" pump between words (check a quiet gap at 100%).
4. Hum: spectrum shows 50/60/100/120 peaks <= -60 dBFS.
5. De-reverb reduction <= 6 dB; no gated/watery tails.
6. Voice midtone -16 LUFS short-term; master -16 LUFS integrated (video: -14), -1 dBTP.
7. Plosives and mouth clicks removed manually.
8. Checked on phone speaker + headphones (both reveal different artifacts).
