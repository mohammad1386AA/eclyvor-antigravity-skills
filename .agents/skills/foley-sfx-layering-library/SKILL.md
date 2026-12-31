---
name: foley-sfx-layering-library
description: Organizes and layers foley/SFX libraries for video - folder taxonomy, naming convention, normalization, edit-layer structure (room tone, foley, design, music), layering recipes for impacts/whooshes/cloth/footsteps and mix levels. Use to build a reusable professional SFX kit.
---

# Foley & SFX Layering Library

A useful SFX library is **searchable, normalized, and licensed**. A useful foley layer is **3 components**: a real recording of the event, a sub/weight layer, and a texture/tail layer. One sound = one file ≠ one sound design.

## 1. Folder Taxonomy (keep it flat-ish, 2 levels max)

```
sfx/
  ambience/      city-hum-01.wav, rain-roof-02.wav, cafe-crowd-03.wav
  foley/
    cloth/       jacket-rip-01.wav, hoodie-rustle-02.wav
    footsteps/   sneaker-wood-01.wav, boot-gravel-03.wav
    props/       door-close-02.wav, spoon-cup-01.wav, paper-turn-04.wav
    organic/     breath-01.wav, swallow-01.wav, bite-crunch-02.wav
  impacts/       sub-boom-01.wav, thud-soft-02.wav, metal-hit-01.wav
  whooshes/      whoosh-short-01.wav, whoosh-reverse-02.wav, air-swoop-03.wav
  risers/        riser-2s-01.wav, riser-4s-02.wav, reverse-cymbal-01.wav
  UI/            click-soft-01.wav, tick-02.wav, notification-03.wav, type-01.wav
  transitions/   cut-hit-01.wav, whip-01.wav, tape-stop-01.wav
  music/         (only licensed tracks, with license.txt next to them)
  _LICENSES/     sources.csv (file, source URL, license, date)
```

## 2. Naming Convention

`<category>-<descriptor>-<variant>.wav` — all lowercase, hyphens, 2-digit variant, no spaces, no personal names.

- Good: `whoosh-short-bright-02.wav`, `footstep-sneaker-wood-01.wav`
- Bad: `Sounds final FINAL2 (1).mp3`, `New Audio.wav`

Keep a `sources.csv`: `file, source_url, author, license, downloaded_at, notes`. This is your legal cover and speeds up re-licensing.

## 3. Normalize & Pre-Flight Each File

- Convert all to **48 kHz, 24-bit WAV** (or 16-bit for space); mono for point sources, stereo for ambience.
- Trim silence at head/tail (keep 20-50 ms); apply a 5 ms fade-in/out to avoid clicks.
- **Peak-normalize to -3 dBFS** for one-shots (leaves headroom in the mix); **-20 to -22 LUFS** for ambience loops; loudness-normalize music to -14/-16 LUFS depending on use.
- Strip metadata (privacy/file size): `ffmpeg -i in.wav -map_metadata -1 -c copy out.wav`.
- Loop preparation for ambience: find a zero-crossing loop point, crossfade 200-500 ms (equal-power) to hide the seam.

FFmpeg batch trim/normalize one-shots:
```bash
for f in raw/*.wav; do
  ffmpeg -y -i "$f" -af "silenceremove=start_periods=1:start_threshold=-50dB,areverse,silenceremove=start_periods=1:start_threshold=-50dB,areverse,afade=t=in:d=0.005,afade=t=out:st=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "$f" | awk '{print $1-0.005}'):d=0.005,loudnorm=I=-18:TP=-3" \
    -ar 48000 -sample_fmt s16 "clean/$(basename "$f")"
done
```

## 4. Layer Structure of a Mix (film-style)

```
L4 DESIGN   sub booms, risers, tails, ambience sweeteners   -18 to -12 LUFS
L3 FOLEY    cloth, steps, props, doors, UI clicks            -24 to -16 LUFS (varies)
L2 DIALOGUE/VO  the star                                     -16 LUFS short-term, peaks -6 dBFS
L1 MUSIC    bed, ducked under dialogue                       -24 to -18 LUFS
L0 AMBIENCE room tone / outdoor bed  (always under everything) -34 to -28 LUFS
```
Always keep a clean **room tone** track (looped at -40 dB) under dialogue so cuts don't fall into digital silence.

## 5. Layering Recipes

| Sound | Layer 1 (event) | Layer 2 (weight) | Layer 3 (texture/tail) |
| --- | --- | --- | --- |
| Footstep on wood | real sneaker-wood take | low thud 60-90 Hz, -8 dB | short room tail 0.3s |
| Door close | real latch click | sub 50-70 Hz thump | reverb 0.4s (room) |
| Impact hit (title slam) | short crack 2-4 kHz | sub-boom 40-60 Hz, 0.5s decay | reverse-cymbal pre-hit + plate tail 1.2s |
| Frosted whoosh (transition) | band-passed noise sweep 400 Hz->3 kHz | low airy layer (high-pass 120 Hz) | 4-8 frame fade tail |
| Cloth/rustle | recorded fabric move | - | high-pass 200 Hz, de-noise lightly |
| UI click | real mouse/tap | tiny high tick 4-8 kHz | 4-6 ms fade |
| Bite/crunch | real bite | low-mid crunch 300-800 Hz | short tail 0.2s |

Mixing an impact: 3 layers with staggered starts (pre-layer 20-60 ms, core at 0, tail +30-80 ms), summed peak -3 to -6 dBFS before the master.

## 6. Editing SFX to match picture

- Cut SFX on the exact frame of the event; for impacts, start 1-3 frames **before** the visual hit (ear leads the eye).
- Trim tails to the cut (fade 30-80 ms) unless the tail is the transition.
- Pitch-shift variation ±5-10% on repeated footsteps/UI sounds to avoid the "machine gun" effect; alternate 3-4 variants randomly (`random(n)` in AE / `noise` in expressions).
- Match the room: dry foley in a dry scene; add a short reverb (0.3-0.8s RT60) for large spaces; don't apply one reverb to everything.

## 7. Anti-Patterns

- Downloading 200 random sound packs with no license log.
- Peak-normalizing ambience to -3 dBFS (it becomes the loudest thing in the mix).
- Using one SFX sample 30 times in a row.
- Every transition gets the same "whoosh-swoosh" pack sound.
- SFX louder than dialogue.
- Layering 5+ clips on one hit (mud; 2-3 is enough).
- Mono ambience in a stereo film (dead center) - use stereo beds.
- Hiss/hum left in foley (50/60 Hz hum, air conditioners).
- Leaving 30 ms+ of head silence on a one-shot (feels late when cut to picture).

## 8. QA Checklist

1. Folder taxonomy + naming convention followed; `sources.csv` complete.
2. All files 48 kHz, trimmed, 5 ms fades, one-shots -3 dBFS peak, ambience -20 to -22 LUFS.
3. Loop points crossfaded (ambience), audible no-click.
4. Layer stack: room tone always present under dialogue.
5. Every big SFX has 2-3 layers (event + weight + texture).
6. Variation applied to repeated sounds (±5-10% pitch, 3-4 variants).
7. SFX peaks fit the mix hierarchy (-18 to -6 dBFS depending on layer; never above dialogue).
8. Master bus loudness checked with ebur128 after all SFX added.
