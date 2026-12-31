---
name: esports-trailer-hype-cut
description: Cuts esports and tournament hype trailers - 3-act trailer structure, roster name slams, countdown rhythm, riser-to-drop edit, team-color grading and broadcast-quality lower thirds. Use for team announcement videos, matchday hype, tournament openers and roster reveals.
---

# Esports Trailer Hype Cut

An esports trailer is a **3-act promise**: tension (0-10s), team/players (10-25s), drop and CTA (25-40s). It is cut like a music video around a riser that resolves into a drop - every name slam and every gameplay cut lands on the grid.

## 1. Structure (40s trailer)

| Act | Time | Content | Audio |
| --- | --- | --- | --- |
| Cold open | 0-4s | Black + one line of text ("6 teams. 1 trophy.") or the loudest crowd moment | Sub rumble, single hit |
| Tension build | 4-12s | 6-10 quick cuts of gameplay, hands on keyboard, coach notes, crowd | Riser 8s, heartbeat at 70-90 BPM |
| Roster reveal | 12-24s | One player per 2-3s: name slam + role + face | Beat builds, each name on a drum hit |
| The drop | 24-34s | Fastest montage: best plays, kills, clutches, goal | Drop at the bar, full music |
| CTA/end card | 34-40s | Logo, date, channel, "Watch on ..." | Music tail + final hit |

## 2. Name Slam System

- Player name: 120-220 px, condensed bold, uppercase, tracking +40; role label 40-56 px under it.
- Slam animation: scale 2.6 -> 1.0 over 6-8 frames with a 2-frame motion blur, then settle, hold 0.8-1.1s.
- Accent bar wipes behind the name in the team color (`#E5B94C` or the org's hex).
- Each player gets a unique portrait crop (face 30-45% of frame height), different angle/lighting per player if possible.
- Background: team color gradient + subtle texture; alternate dark/light per player for rhythm.

## 3. Beat and Grid

- Pick a track 120-150 BPM; trailer drops are often half-time (70-75 BPM feel) with a double-time montage section.
- Cut points: every bar (4 beats) during builds, every 2 beats during roster, every 1 beat (or 1/2) in the drop.
- A "countdown" rhythm works: cuts at 4-3-2-1 beats before the drop, each shorter than the last.
- Riser: 6-10s, rising filter from 300 Hz to 8 kHz; cut the riser 1-2 frames before the drop for a 100 ms "breath" (silence), then the drop.

## 4. Visual Language

- Grade: cool steel shadows + team accent; add a 10-15% team color split tone. Keep skin natural.
- Speed ramps: 100% -> 25% (0.6s) on clutch moments, snap back on the drop frame.
- Shake: 4-8 px on hits only; flash frames 1-2 at 50-70% on roster names and drop.
- Use real broadcast/observer gameplay, not phone recordings of screens if avoidable.
- Overlay a tournament HUD: scoreline graphic bottom-center (`y 84%-92%` for horizontal), 2-4 px team color borders.
- Add subtle lens flares/streaks from the team light color (max 2 per trailer).

## 5. Lower Thirds (broadcast style)

| Element | Spec |
| --- | --- |
| Name plate | 48-64 px bold, left-aligned x 5%-8%, y 78%-86% |
| Role text | 28-34 px, 70% opacity, under the name |
| Accent bar | 6-8 px vertical bar at the left edge in team color |
| In/out | Slide 24 px + fade 0.3s ease-out; out with 0.25s slide |

## 6. Audio Design

- Music: licensed epic/trap/dubstep hybrid; no recognizable commercial hits (broadcast/copyright risk).
- Layered SFX: crowd swell (4-6s), keyboard/mouse clicks, scoreboard beeps, sub impacts on slams, air-raid style riser.
- Mix: music -18 to -16 LUFS under SFX peaks; SFX hits -6 to -3 dBFS; master -14 LUFS integrated, -1 dBTP.
- Play-by-play voice (optional): 1-2 lines with broadcast EQ (high-pass 100 Hz, +2 dB at 3 kHz, 3:1 compression).

## 7. Copy and Certification

- Trailer text is short: one stat per card max ("3x Champions", "12-0"), dates and times in the viewer's timezone.
- Do not show other teams' logos without permission (sponsor/legal).
- Use the broadcaster's official assets for event branding; respect usage rights for game footage.

## 8. Anti-Patterns

- No musical drop (trailer has no moment).
- Uniform-length player slams with the same background and angle.
- Overcrowded overlays (scoreboard + lower third + chat + logo + team logos at once).
- Dubstep of 10 years ago as the only track choice.
- Unlicensed commercial soundtrack (YouTube copyright claim on a tournament opener).
- Team colors clashing with the team's own brand palette.
- A 2-minute trailer without a second act.

## 9. QA Checklist

1. Drop lands on a bar after a riser + 100 ms breath.
2. Each roster name slam on a hit, <= 2.5s apart, unique portrait treatment.
3. No cut over 2 beats in the drop section.
4. Grade consistent; team color matches brand hex.
5. All spelling of player names/roles double-checked with the org.
6. Music/SFX peaks: SFX -3 to -6 dBFS; master -14 LUFS, -1 dBTP.
7. End card holds >= 3s with date/time/URL readable.
8. 16:9 master + 9:16 cutdown exported for socials.
