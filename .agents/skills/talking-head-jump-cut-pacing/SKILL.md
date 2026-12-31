---
name: talking-head-jump-cut-pacing
description: Makes a raw talking-head recording feel edited and fast with jump cuts, invisible cuts (J/L cuts, punching), B-roll cover, and a silence/breath cleanup workflow. Covers silence thresholds, cut rhythm, zoom alternation, and how to avoid the robotic "every 1.5s" cadence.
---

# Talking-Head Jump-Cut Pacing

A raw talking head has 20-45% dead air, repeated takes and filler words. The goal is a **conversational rhythm**, not a metronome: cuts land on thought boundaries, breaths get covered, and every 2nd or 3rd cut gets a visual cover so the viewer never sees a classic "jump cut seam".

## 1. Pre-Cut Analysis

1. Transcribe with word timestamps (Whisper: `--model medium --word_timestamps True`).
2. Mark: false starts, repeated sentences (keep the last take), filler clusters ("um, uh, like" 2+ in a row), and pauses > 400 ms.
3. Delete in passes: Pass 1 = content (repeated sentences, tangents), Pass 2 = dead air, Pass 3 = breath/filler micro-cuts.

## 2. Silence and Breath Thresholds

| Target | Threshold | Notes |
| --- | --- | --- |
| Dead pause removal | silence > 350-400 ms at -35 dB | keep 120-180 ms pad around speech |
| Breath micro-fade | -32 to -38 dB, 60-90 ms | fade don't delete, keeps words intact |
| Filler word "um" | cut entire word + 40 ms room tone | do not cut the consonant of the next word |
| Sentence-to-sentence gap | 1-2 frames (33-66 ms at 30 fps) | < 1 frame clicks |

FFmpeg rough pass:

```bash
ffmpeg -i raw.mp4 -af "silenceremove=stop_periods=-1:stop_duration=0.38:stop_threshold=-35dB:stop_silence=0.15" -vf "select='gt(scene,0)',setpts=N/FRAME_RATE/TB" -c:v libx264 -crf 16 -c:a aac -b:a 192k rough_cut.mp4
```

## 3. Cut Rhythm (do not make it metronomic)

- Vary segment lengths: **0.8s / 1.4s / 2.2s / 3.5s** in irregular order. Average 1.6-2.4s for a punchy 30-45s short.
- Hard cut only on a **new thought**: subject change, verb change, or emphasis. Never cut mid-clause for rhythm's sake.
- Alternate visual treatment every 2-4 cuts: `punch-in 1.08` -> normal -> `punch-in 1.15` -> B-roll cover -> reframe left/right.
- Leave one "anchor" wide shot per 15-20s so the viewer re-orients (prevents fatigue).
- J-cut the audio of the next sentence 4-8 frames before its picture for smoother flow; L-cut the previous breath under the new shot.

## 4. Cover Shots for Jump Cuts (the 4 staples)

1. **Punch-in**: scale 108% and re-center on the eyes; alternate 108% / 115% / 122%.
2. **Reframe**: crop to the left or right third so a seam reads as a new angle.
3. **B-roll**: 1.2-2.5s of the object/topic being discussed, cut on the verb.
4. **Overlay card**: 3-5 word claim on an obsidian card `#0B0B0D` at 80% for 1.0-1.4s.

A cut with no cover and no framing change is fine occasionally (it signals "real, unscripted"), but 3 in a row looks broken.

## 5. Zoom / Framing Values

| Shot | Scale | Position |
| --- | --- | --- |
| Wide anchor | 1.00 | centered, head-top margin 8-10% |
| Medium punch | 1.08-1.12 | eyes on upper third line |
| Tight emphasis | 1.18-1.25 | eyes at 38% from top |
| Reframe L/R | 1.10 | subject on opposite third from previous shot |

Never exceed 1.30 on 1080p source (soft image). Shoot 4K if you plan heavy punch-ins.

## 6. Audio Continuity

- Keep a room-tone bed under every cut (`room_tone.wav` looped at -40 dB) so silence never drops to digital zero - digital zero screams "edit".
- Add a subtle crossfade of 1-2 frames on every audio cut to avoid clicks.
- Match loudness across segments after cutting: normalize each segment to -16 LUFS short-term, then master body to -14 LUFS integrated / -1 dBTP.
- De-ess before compression if sibilance spikes above 6 kHz are visible.

## 7. Filler-Word Policy

- Cut "um/uh" that are standalone. Keep the ones inside a stressed phrase if cutting them breaks the melody of the sentence.
- Cut "like, you know" only when they cluster. One per sentence sounds human.
- Never cut so aggressively that consonants clip; always listen to a 2s window at 0.5x around each cut.

## 8. Anti-Patterns

- Cutting on a fixed beat grid regardless of speech - sounds mechanical.
- Cut after every single sentence with the same punch-in (viewer sees a pattern after 4 cuts).
- Removing all breaths - speaker sounds like a text-to-speech engine.
- Hard jump from wide to tight on the same take without cover (reads as a glitch).
- Leaving "let me start over" or repeated intros in.
- Relying on a "silence remover" auto-edit without hand-checking each cut for clipped phonemes.

## 9. QA Checklist

1. Zero dead gaps > 400 ms remain.
2. No cut clips a word; check first/last 2 frames of every segment.
3. Average segment length 1.6-2.4s with at least 3 different lengths per 15s.
4. Every 2nd-3rd cut has a visual cover (punch-in, reframe, B-roll).
5. Room tone is continuous; no digital-zero silence.
6. Loudness consistent across segments; final -14 LUFS / -1 dBTP.
7. Watch once muted - the visual rhythm alone should feel energetic.
