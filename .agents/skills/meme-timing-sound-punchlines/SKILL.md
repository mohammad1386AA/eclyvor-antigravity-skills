---
name: meme-timing-sound-punchlines
description: Places meme sounds, reaction clips and visual punchlines with frame-accurate comedy timing - hit the beat 2-4 frames before the smile, sound-level hierarchy, punchline isolation, and when NOT to use a meme. Use for comedy edits, commentary, stream clips and relatable reels.
---

# Meme Timing & Sound Punchlines

Comedy lives in **anticipation + isolation**. The punchline works when the setup has rhythm, the sound hits 2-4 frames before the visual gag, and nothing else competes for the ear in that moment.

## 1. The Comedy Beat Grid (30 fps)

| Element | Timing relative to the punchline frame `P` | Notes |
| --- | --- | --- |
| Setup line ends | P - 12 to P - 8 | Leave a 0.25-0.4s gap before the gag |
| Sound effect starts | P - 3 to P - 2 | The ear leads the eye |
| Visual gag frame | P | Hard cut or freeze |
| Secondary visual beat | P + 4 to P + 8 | Reaction / zoom / text |
| Cut to next line | P + 10 to P + 16 | Don't over-hold the laugh |

At 60 fps, double the frame offsets (SE at P-5, secondary at P+10).

## 2. Sound Hierarchy (so the punchline lands)

| Layer | Level (LUFS short-term or dB below voice) | When |
| --- | --- | --- |
| Voice | -16 LUFS short-term | Always primary |
| Meme SFX | peak -6 dBFS, ~-18 LUFS | Only on the punchline |
| Music | -26 to -24 LUFS | Ducks -6 dB during punchline (sidechain) |
| Ambience | -34 LUFS | Continuous bed |

- **Duck everything** (music, ambience) by -6 to -9 dB for 250-500 ms behind a punchline SFX.
- One SFX per joke. Two sounds on the same beat = mud.
- Never let the meme SFX overlap a spoken stressed syllable - place it in the gap before or right after the word, not on top.

## 3. Visual Gag Vocabulary (use sparingly)

| Gag | Mechanics | Best use |
| --- | --- | --- |
| Freeze + zoom | Freeze frame, 1.0 -> 1.15 over 6 frames, hold 0.4s | Awkward line, fail |
| Whip-pan reaction | 4-frame directional blur into a reaction face | "wait what" |
| Vine boom / bass drop | 0.4-0.8s low boom | Realization |
| Record scratch + freeze | Music stops, freeze | "That's me. I'm the problem." |
| Slo-mo replay | Speed 0.35x for 0.8-1.2s | Fail, hit, spill |
| Text zoom punch | Text scales 1.0 -> 1.12 on the stressed word | Caption jokes |
| Cut to black 4 frames | 0.13s black, then the reaction | Deadpan "no." |

## 4. Meme Sound Sourcing & Legality

- Prefer royalty-free / platform-library sound effects (TikTok Commercial Library for business accounts); don't rip copyrighted meme audio for ads.
- Keep a small, organized SFX library: `/sfx/whoosh/`, `/sfx/impacts/`, `/sfx/comedy/`, `/sfx/risers/` with normalized -6 dBFS peaks and 48 kHz mono/stereo.
- Trim SFX tails (most downloaded clips carry 200-500 ms of silence + hiss). Use `silenceremove` or cut to the first transient.
- Avoid trends older than ~6 months; check the sound's current usage page if it feels stale.

## 5. Punchline Isolation Technique

1. Cut 0.2-0.3s of true silence (not room tone) right before the gag.
2. Drop the music by -8 dB for 0.3s across the cut with a 60 ms ramp.
3. Hit the SFX at P-2, then let the reaction hold 0.6-0.9s in the new quieter mix.
4. Reinstate the music on the next cut, not gradually (fade-in 80 ms).

In FFmpeg, an automated duck: `sidechaincompress=threshold=0.03:ratio=12:attack=5:release=180:level_sc=0.6` keyed by the SFX track.

## 6. Matching Sound to Joke Type

| Joke | Sound family | Avoid |
| --- | --- | --- |
| Fail / awkward | short thud, record scratch, air horn (rarely) | long laugh tracks |
| Realization | 808 bass drop, sub boom | high-pitched squeak |
| Shock | reverse cymbal + hit | cartoon boing |
| Relatable pain | sigh, windows error, "bruh" | loud metal |
| Sarcasm | tiny "ding" or "wrong" buzzer | full song clip |

## 7. Anti-Patterns

- Meme SFX on every cut (fatigue; viewers tune out in 5s).
- Voice buried under the SFX - always lower the SFX, never the voice.
- Using a clap/boom on the setup instead of the punchline.
- 4-year-old sound that reads as outdated to the niche's audience.
- Putting a text caption explaining the joke on the same beat.
- Emoji captions over a visual gag (double explanation).
- Copyrighted movie audio in a monetized/brand video.

## 8. QA Checklist

1. Sound starts 2-4 frames before the visual gag (30 fps).
2. Silence gap of 0.2-0.4s before the punchline.
3. Music ducks 6-9 dB under the punchline and returns on the cut.
4. Only one SFX per joke; no SFX on the setup.
5. SFX tail trimmed; no hiss.
6. Voice remains the loudest element (-16 LUFS short-term), master -14 LUFS / -1 dBTP.
7. Watch with the sound *off* (the gag still works) and with the eyes closed (the joke still has rhythm).
