---
name: automotive-car-edit-cinema
description: Edits car films and automotive reels (reveal, roll-by, rolling shots, engine detail, drift/hype) with engine sound design, speed-ramp and whip transitions, cool teal-steel grades and a synced beat-cut rhythm. Use for dealership, detailing, tuner and car-community videos.
---
> **Global Taste Rule:** Always enforce root [AGENTS.md](../../../AGENTS.md) — anti-AI-slop, asymmetric human pacing, organic texture, zero template clichés.

# Automotive Car Edit Cinema

Car content sells **sound and motion**. Three pillars: a low, cool grade; mechanical sound design (don't cover the engine with music); and cuts that ride the car's motion vector (roll-by, rev match, gear shift).

## 1. Shot List (20-35s reel, 30-60s film)

| Shot | Length | Note |
| --- | --- | --- |
| Ignition / key / start button | 0.5-1.2s | Engine start as the hook sound |
| Exhaust rev (macro, rear) | 1.0-1.5s | Sync RPM beats to cut |
| Rolling shot (tracking car) | 2.0-3.5s | 1/50 shutter for natural motion blur |
| Wheel / brake caliper detail | 0.6-1.0s | Close macro, low angle |
| Roll-by (car passes camera) | 1.0-2.0s | Cut on the pass frame; add a whoosh |
| Interior / steering / gear shift | 1.0-2.0s | Match-cut on the shift |
| Front 3/4 hero static | 1.5-2.5s | Slow push-in |
| Aerial (if available) | 2.0-3.0s | Top-down or high-angle tracking |
| End card | 1.5-2.5s | Model badge + spec or handle |

## 2. Beat Structure (30s, on a ~128 BPM track = 1 beat 0.469s, 1 bar 1.875s)

- 0-2s hook: ignition + one exhaust rev + text "Cold start".
- Bars 1-4: engine sound and macro details; music fades in from bar 2.
- Bars 5-8: rolling shots cut on every 2 beats.
- Bars 9-12: fast section - roll-by, drift, speed ramp, whip transitions.
- Bars 13-16: hero hold + end card, engine idle under the last line.

## 3. Engine & Exhaust Sound Design

- Record or source clean pass-by clips: idle (800-900 RPM), rev (2.5-6k), exhaust pop. Keep engine peaks at -6 to -3 dBFS, music bed ducked to -22 to -20 LUFS under engine accents.
- High-pass the engine at 40 Hz, add 1-2 dB at 200-400 Hz for body, +2 dB at 2-4 kHz for bite, de-harsh at 6-8 kHz with a narrow cut.
- Layer: idle bed + rev accents + tire/road noise (soft, -30 LUFS) + one mechanical tick on gear changes.
- On the rev-to-redline, use speed-ramp to 40% for 0.6-1.0s then snap to 100% on the shift frame.

## 4. Color Grade (cool, cinematic)

- Steely teal shadows (`#0E1A20` lifted tint), neutral-warm highlights; "teal-orange" taken to 60% (not full orange skin).
- Paint color fidelity is critical: qualify the car's paint hue and protect saturation (`HSL` isolate) before applying the grade.
- Add a subtle blue hour split-tone: shadows +5 blue, highlights +4 warm.
- Contrast S-curve, clarity +10 on the body panels, grain 4-6%, mild halation on headlights.
- Sky replacement optional if the original is blown-out white (mask + 30% feather to keep the car's roof edge clean).

## 5. Motion & Transitions

- Use the car's motion as the wipe: direction of the car = direction of the whip/whip-blur cut.
- Speed ramps: 100% -> 35% (0.5s) on corner apex, snap to 120% -> 100% on exit.
- Camera shake: 4-8 px amplitude at 12-18 Hz on exhaust revs only, 0.3-0.6s duration.
- Add a 2-frame flash-white only on the exhaust pop, max 2 per edit.
- Zoom punch 1.0 -> 1.08 on the badge/text reveal.

## 6. Text and Overlay

- Specs: tabular numerals 44-64 px, labels in 28-32 px, accent `#E5B94C` or `#C9D6DF`.
- Model name: uppercase, letter-spaced (+160), 72-110 px, appears on the hero shot.
- Keep captions at `y = 64%-72%`; on Reels keep clear of the right rail.
- Persian: Vazirmatn Bold for captions, 48-60 px RTL.

## 7. Audio Mix

- Engine -6 dBFS peaks; music -18 to -16 LUFS; mix master -14 LUFS integrated, -1 dBTP.
- Cut the music on the ignition (first 0.3-0.5s pure engine), bring it in on the first bar.
- No lyrics over the engine rev (vocal competes with the sound the viewer came for).

## 8. Anti-Patterns

- Loud trending song drowning the exhaust (car audience will comment negatively).
- Over-orange LUTs that shift a red car to neon orange.
- Too many speed ramps (keep 2-4 per 30s).
- Time-lapse of a car wash/wipe that looks like a stock template.
- Unlicensed music in dealer ads (use commercial library / licensed track).
- Rotating/zooming on stills with no engine or motion (kills the genre).
- Text over the car's front grille/badge.

## 9. QA Checklist

1. Engine sound intact and dominant on start/rev moments.
2. Paint color accurate after grade (compare before/after in vectorscope).
3. Shutter: rolling shots shot at 1/50-1/60 for natural blur; slow-mo from 120 fps.
4. Cut points on beats/shifts; whip directions match car vector.
5. Speed ramps: 2-4 max, pitch-clean audio handling (no pitched music).
6. Text legible at phone size, not on the badge.
7. -14 LUFS integrated, -1 dBTP.
8. End card holds >= 1.5s.
