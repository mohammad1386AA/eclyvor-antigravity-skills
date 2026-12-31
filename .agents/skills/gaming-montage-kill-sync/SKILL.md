---
name: gaming-montage-kill-sync
description: Edits gaming montage clips - kill-on-beat syncing, hitmarker sound layering, micro-zoom punches on kills, quick cuts between fights, and a clean HUD crop. Use for FPS/Valorant/CS/Warzone montages, highlight reels and stream clip compilations.
---

# Gaming Montage Kill-Sync

A montage is **rhythm + closure**: every kill lands on a beat or a cut, the dead time between fights disappears, and each clip ends right after the payoff. Do not show the walk-up to the fight - start 0.5-1.0s before the first shot.

## 1. Clip Selection and Trim Rules

- Start: 0.4-0.8s before the first engagement (view target, pre-aim, or peek).
- End: 0.2-0.4s after the last kill/death cam, then cut.
- Keep clips 2-6s; if a fight has 3+ kills, split it into a "sequence" of 6-10s max.
- Drop any clip that has no kill, no clutch, or no skill expression (movement tech, insane flick, headshot).
- Order by escalation: opening = solid double kill; mid = flicks; finale = ace/clutch.

## 2. Beat Grid Sync

1. Find BPM (`bpm = 60/beat_s`) and beat length in frames (`beat_s * fps`).
2. Put a **cut on every 1 or 2 beats**; the kill (headshot frame) lands on the downbeat.
3. For a 128 BPM track: beat = 0.469s = 14.06 frames at 30 fps; use 14 frames (slightly fast is fine).
4. If the kill is off-beat, slip the clip (not the music) so the kill frame lands on the beat. Tolerance <= 2 frames.

| BPM | Frames/beat @30 | Frames/beat @60 |
| --- | --- | --- |
| 100 | 18 | 36 |
| 120 | 15 | 30 |
| 128 | 14.06 | 28.1 |
| 140 | 12.86 | 25.7 |
| 150 | 12 | 24 |

## 3. Kill Accent Layers

| Layer | Timing | Level |
| --- | --- | --- |
| Game audio (hitmarker/headshot ding) | native frame | 0 dB baseline |
| Music | continuous | -6 to -3 dB under SFX |
| Sub impact (50-70 Hz, 0.2-0.4s) | on the kill frame | peak -8 dBFS |
| Crisp crack/headshot layer (2-4 kHz transient) | kill frame + 0 | peak -6 dBFS |
| Micro zoom punch 1.0 -> 1.12 in 3 frames | kill frame | returns to 1.0 over 6 frames |
| 1-2 frame white flash (40-60% opacity) | kill frame | max 4-5 per montage |

Avoid a full stock "ding" on every kill (comedy of repetition); layer only on the climax kills.

## 4. Transitions

- Cut-type: **match-cut on motion** (recoil -> recoil, slide -> slide, whip pan in-game).
- Zoom-through (1.0 -> 1.5 over 5 frames + 3-frame flash) into the next clip.
- Speed ramp the last 0.3s before a cut to 250% (exit) and first 0.2s of next clip from 150% -> 100% (entry).
- No fancy 3D spinner transitions; they break the rhythm.

## 5. HUD and Frame Cleanup

- Crop out the kill feed or chat if it's distracting, or move/hide the webcam; keep the minimap if it conveys info.
- Add a **letterbox** (2.35:1) to make HUD-less gameplay feel cinematic; remove the HUD entirely if your game allows it (toggle in settings).
- Hide stream overlays, fonts are unreadable when zoomed - re-add your own smaller overlay if needed.
- Colour: raise saturation +10-15 on gameplay, keep the HUD readable; bloom/glow is OK but don't blow out.

## 6. Player License and Fair Play

- Show the game's official footage/creation-tools rules; many games allow monetized montages with in-game footage, but music licensing is on you (use copyrighted-free/trend audio per platform rules).
- Do not present cheats, aimbots or exploits as a flex; no clips from cheater lobbies.
- Credit teammates/opponents if their clips are used.

## 7. Grade and Motion Feel

- Contrast +15-25; slight teal-cool shadows; clarity +10.
- Add a subtle 3-5% motion blur (shutter 180°) only if the source is 60 fps; don't blur 30 fps capture.
- Add a 0.5-1 px chromatic aberration on impacts for punch; keep it off the HUD text.
- Shake: 3-6 px amplitude 20 Hz for 0.1-0.2s on heavy impacts.

## 8. Audio Master

- Game audio normalized to -16 LUFS; music to -14 to -13 LUFS; master -14 LUFS / -1 dBTP.
- High-pass game audio at 60-80 Hz (kills rumble), add +2 dB presence at 3 kHz for hitmarker clarity.
- Keep the last 0.3s of each kill's headshot ding audible before the cut.

## 9. Anti-Patterns

- Clips starting before the player even sees an enemy (dead air).
- Kill not on beat (the entire genre).
- Stock WOOSH/DING on every cut (generic "2015 montage").
- Watermarks/streamer overlays covering the kill feed.
- 14-minute "montage" with 4-kill clips.
- A 5s intro logo animation before the first kill.
- Using cheater/exploit clips.

## 10. QA Checklist

1. Every clip starts <= 0.8s before the first engagement and ends 0.2-0.4s after the last kill.
2. Kill frame lands within 2 frames of the beat.
3. Kill accent layers aligned to the kill frame; not every kill has an SFX.
4. Transitions are motion match-cuts/zoom-throughs, no spinner transitions.
5. Stream overlay/HUD distractions cropped or hidden.
6. Grade contrast/saturation consistent across all clips (match white balance too).
7. -14 LUFS, -1 dBTP; no clipping from SFX stacking.
8. Finale is the best clip of the set.
