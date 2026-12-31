---
name: sidechain-ducking-music-under-voice
description: Ducks music and ambience under dialogue with clean envelopes - sidechain compression settings, manual keyframed ducking, FFmpeg sidechaincompress recipes, ramp times, and the target dB-below-voice numbers. Use so speech stays clear on any speaker.
---

# Sidechain Ducking: Music Under Voice

Goal: **voice is always intelligible; music drops just enough and returns smoothly**. Target: music sits 12-18 dB below the voice during speech and comes up 4-8 dB in gaps. Ducking should be felt, not heard as pumping.

## 1. Target Levels

| Element | During speech | In gaps |
| --- | --- | --- |
| Dialogue / VO | -16 LUFS short-term (peaks -6 dBFS) | - |
| Music bed | -28 to -26 LUFS (12-14 dB below voice) | -22 to -20 LUFS |
| Ambience | -32 to -28 LUFS | -30 to -26 LUFS |
| SFX (accents) | duck -4 dB under voice or avoid | -12 to -8 LUFS |

- The exact offset depends on music density: dense mixes need 15-18 dB; sparse piano can be 10-12 dB.
- Human ear: speech intelligibility needs voice 10+ dB above everything in the 1-4 kHz range - check a spectrum if unsure.

## 2. Sidechain Compressor Settings (music bus keyed by voice)

| Parameter | Value | Notes |
| --- | --- | --- |
| Threshold | -24 to -18 dBFS (voice key) | lower threshold = ducking engages earlier |
| Ratio | 4:1 to 8:1 | 6:1 default for music |
| Attack | 10-30 ms | fast enough to clear before the word |
| Release | 250-500 ms | smooth return; 400 ms default |
| Knee | 4-8 dB (soft) | avoids hard pumping |
| Makeup / range | -12 to -18 dB max reduction | limit depth if the plugin has a range control |
| Sidechain filter | 200 Hz-4 kHz band on the key | prevents bass/plosives from triggering |

In Resolve Fairlight: Dynamics on the music bus -> sidechain input = dialogue bus; threshold -20, ratio 6:1, attack 15 ms, release 350 ms, knee 6.
In Premiere: music clip -> `Essential Sound > Music > Ducking` (Duck against Dialogue) auto-generates keyframes; adjust sensitivity 4-6/10 and ducking amount -12 to -16 dB.
In Audition: `Effects > Amplitude and Compression > Multiband Compressor` with sidechain, or the `Ducking` effect (manual envelope).

## 3. Manual Keyframed Ducking (most control)

If the voice has pauses, keyframing beats a compressor:
1. Place the voice track; duplicate it to a "key" track and run a gate/expander or generate a speech-activity envelope.
2. Or simply mark each spoken phrase start/end and add keyframes on the music volume: -12 dB 2 frames **before** phrase start; back up to 0 dB at phrase end + 300-500 ms (release ramp).
3. Attack ramp 60-120 ms (skip the frame before the word); release 300-600 ms.
4. Keep a base offset: the music bed sits at -4 to -6 dB even in gaps relative to the music's mastered level, so the gap never jumps louder than the intro.

FFmpeg via `sidechaincompress`:
```bash
ffmpeg -i music.wav -i voice.wav -filter_complex \
"[1:a]highpass=f=150,lowpass=f=4000,compand=sor=0.1:lis=1[sc];\
 [0:a][sc]sidechaincompress=threshold=0.05:ratio=6:attack=15:release=400:knee=6:makeup=1:level_sc=1[duck];\
 [1:a][duck]amix=inputs=2:weights='1 0.6':normalize=0[mix]" \
 -map "[mix]" out.wav
```
- `threshold=0.05` (≈ -26 dBFS), `level_sc=1` sets the key level; adjust `ratio` 4-8, `release` 300-500 ms.
- `amix` weights: voice 1.0, music 0.5-0.65 (≈ -6 to -9 dB) on top of the sidechain.
- If `sidechaincompress` isn't in your build: `ffmpeg -filters | grep sidechain` to check.

Python-free alternative: `volume` filter with `eval=frame` and an expression driven by `sendcmd`? Simpler to generate keyframes in a script:
```python
# write a sendcmd file that sets music volume every 50ms based on voice RMS
```

## 4. Music Bus Processing With Ducking

- Put the **duck before** the music bus EQ/limiter: so the compressor sees the ducked signal, and the limiter doesn't bounce.
- EQ the music itself: cut 1-4 kHz by 2-3 dB on the music bus (carves the speech band) - this lets you keep music louder with the same intelligibility.
- A gentle low-pass at 12-14 kHz on the music can also help reduce harshness over VO.
- Mono-compatibility: the voice should be center; music wide stereo is fine.

## 5. Special Cases

| Case | Approach |
| --- | --- |
| Music has vocals | either avoid, or sidechain it harder (-18 dB) and EQ-carve 1-4 kHz |
| Dialogue + crowd ambience | duck the crowd -8 to -10 dB (not -15) - it should still feel live |
| Fast edits (no gaps) | ducking stays engaged the whole time; set the music floor to -14 dB relative |
| Podcast with intro music | intro music up at -14 LUFS, duck to -28 when speech starts (fade 300 ms) |
| Phone-recorded voice | duck music -16 to -18 dB; the voice has less clarity |

## 6. Anti-Patterns

- Compressor attack too slow (5-10 ms? that's fast) or too fast (1-2 ms can cause clicks; 10-30 ms is the range) - actually too slow = voice starts over loud music.
- Release too short (< 100 ms) -> pumping up and down between words ("breathing music").
- Release too long (> 1.5s) -> music stays low through the gaps.
- Ratio 20:1 (hard on/off pumping).
- Sidechain key without a high-pass -> bass notes trigger the duck.
- Ducking after the master limiter (limiter reacts to the un-ducked peaks).
- Not checking intelligibility on a phone speaker (the bass hides the voice most on small speakers).
- Automating volume but forgetting the music's intro/outro level (jumps from loud to quiet).

## 7. QA Checklist

1. Voice at -16 LUFS short-term; music -28 to -26 LUFS during speech (12-14 dB below).
2. Music in gaps -22 to -20 LUFS (4-8 dB lift, no jarring jump).
3. Attack 10-30 ms, release 250-500 ms, knee 4-8 dB, ratio 4-8.
4. Sidechain key high-passed 150-200 Hz, low-passed ~4 kHz.
5. Music bus EQ carve -2 to -3 dB at 1-4 kHz.
6. Ducking applied before master limiter.
7. Listen on phone speaker + earbuds: every word clear, no pumping.
8. Master -14 LUFS integrated (social), -1 dBTP.
