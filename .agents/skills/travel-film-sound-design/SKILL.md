---
name: travel-film-sound-design
description: Edits travel films and reels with location-driven sound design - ambience beds, transition whooshes matched to geography, music arc, voiceover/narration balance and a colour journey across scenes. Use for travel vlogs, destination reels and tourism promos.
---

# Travel Film Sound Design

Travel films live on **place**: the sound of a place (market, rain, train, waves) puts the viewer there more than the picture. Design the audio map before cutting, and let the music arc follow the journey's geography.

## 1. Pre-Production: Location Sound Map

For every location, list 2-3 signature sounds and 1-2 music moods:

| Location | Ambience bed | Signature foley | Music mood |
| --- | --- | --- | --- |
| Airport | Terminal hum, PA chime | Roller bag wheels, boarding pass rip | Hopeful, building |
| Old city market | Crowd chatter, distant calls | Tea glass, coins, bicycle bell | Percussive, warm |
| Mountain pass | Wind, birds | Boots on rock, zip, breath | Expansive, strings |
| Beach | Waves, gulls | Footsteps in sand, camera shutter | Bright, guitar/lo-fi |
| Night street | City hum, distant traffic | Scooter, neon buzz | Synth, cool |

## 2. Ambience Beds (the glue)

- Loop 30-60s of real ambience per location; crossfade 0.5-1.5s between scenes.
- Normalize ambience to **-30 to -26 LUFS**; the bed should be felt, not heard.
- Add a subtle 0.5-1 dB dip in the bed under speech (-20 dB relative if using a ducking curve).
- Keep beds **spatial**: wide stereo for outdoors, narrow mono for a taxi/interior; use a short reverb on indoor beds only.
- Fade the ambience in from 0 over 1.5-2s at the start; never begin a travel film in digital silence.

## 3. Music Arc Across the Journey

| Film moment | Music energy | Notes |
| --- | --- | --- |
| Opening (departure) | Low, one instrument | Let ambience lead the first 3-5s |
| Arrival/explore | +30% energy, add drums | Cuts land on the beat |
| High point (view, view, activity) | Full arrangement, swell | The single biggest music peak |
| Reflection/night | Strip back to piano/strings | Dialogue or VO can lead |
| Closing | Resolve, single line | Fade with ambience tail |

- Pick one track + one reprise, or a 2-3 track palette with matching key/tempo so transitions are seamless.
- Cut music at natural phrase ends when changing tracks; 0.5-1s crossfades only.

## 4. Transition Sound Language

- **Move between locations**: a whoosh + ambience crossfade. Let the ambience of the new place arrive 4-8 frames before the picture (sound J-cut) - it hides the cut.
- **Speed ramp**: riser into the ramp, reverse-cymbal at the exit.
- **Match cut**: sync a foley hit (camera click, door) on the cut frame.
- Avoid the same whoosh on every transition - use ambience J-cuts as the primary glue and whooshes only on 3-5 big transitions.

## 5. Voiceover / Narration

- Record VO separately at home (quiet room, 10 cm from the mic) - never use the wind-hit camera mic for VO.
- Level: VO -16 LUFS short-term, music ducked -10 to -12 dB under VO with 100-200 ms attack/release.
- Tone: confessional, past tense, 1-2 sentences per shot max, leave pauses for the visuals.
- If it's a music-only film, add 2-4 **in-the-moment** dialogue lines (talking to camera) instead of VO - more authentic.

## 6. Colour Journey

- Tie the grade to geography: tropical = cyan/teal + warm sun; desert = amber + dusty shadows; city night = neon magenta/cyan; snow = cool blue with soft highlights.
- Move the grade gradually over the film: use a timeline-wide LUT and per-scene trims, not jarring jumps.
- Protect skins across different light; use HSL qualifiers rather than global warmth.
- Add grain 4-6% for cohesion across cameras (phone + mirrorless + drone).

## 7. Visual Edit Rules

- Include **human element** in the first 5s (face, hand, feet) - landscapes alone underperform.
- Mix shot sizes: establishing wide -> detail -> person in place (wide/medium/close within each location).
- Use motion (walking, driving, boat, train) to cut; jump over the boring travel time.
- Text: location tag (city/country + date) 32-42 px, bottom-left, first 1.5-2s of the scene.

## 8. Anti-Patterns

- Music-only with no ambience (the film feels like a slideshow).
- Whoosh on every cut.
- Loud, over-compressed music killing the ambience.
- 30s of drone footage with no human/ground-level shot.
- Using a location's cliche cliche (Eiffel Tower accordion) unless it earns the moment.
- Drone audio kept in the timeline (always mute; replace with a wind bed from the ground).
- Jump-cut on camera shake between shots without a transition cover.

## 9. QA Checklist

1. Each location has >= 1 real ambience bed at -30 to -26 LUFS.
2. Ambience J-cuts precede big location changes.
3. Music arc: one clear peak; VO ducking verified.
4. Whoosh count <= 5 per 60s.
5. Colour journey: each location grade matched and skin-safe.
6. Location tags correct (spelling!), appear in the first 1.5s of each scene.
7. Drone/camera wind noise removed.
8. Master -14 LUFS (reels) / -16 LUFS (long film), -1 dBTP.
