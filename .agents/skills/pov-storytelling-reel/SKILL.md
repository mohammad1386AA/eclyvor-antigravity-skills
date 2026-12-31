---
name: pov-storytelling-reel
description: Scripts and edits POV-style narrative reels (first-person, "POV:" text hook, episodic beats) - beat sheet timing, shot language, text POV overlays, voiceover or caption-only storytelling, loop endings. Use for relatable story, text-story or cinematic POV content.
---

# POV Storytelling Reel

First-person perspective video where the viewer *is* the main character. Works for relatable story, moody cinematic vignettes, and text-story reels. The engine is: **specific situation + rising tension + a turn + a 1-line landing**.

## 1. POV Hook Formats

| Type | On-screen POV text | Video length | Opening shot |
| --- | --- | --- | --- |
| Situation POV | "POV: you're the one who has to tell them" | 12-25s | Over-the-shoulder / handheld |
| Time-travel POV | "POV: it's 3am and you can't sleep" | 15-30s | Slow push on a dark room window |
| Dialogue POV | "POV: they texted 'we need to talk'" | 15-25s | Phone screen close-up |
| Mundane-horror | "POV: you notice the door was open" | 10-20s | Still wide + subtle zoom |
| Job-specific POV | "POV: you're a video editor on a deadline" | 15-35s | Screen + hands + coffee |

POV text: 60-80 px, top-center `y = 14%-20%`, white `#F4EBDD` with 4 px black stroke, appears frame 1.

## 2. Beat Sheet (typical 22s)

| Beat | Time | Purpose | Shot / treatment |
| --- | --- | --- | --- |
| 1 Situation | 0-3s | POV text + establishing frame | Wide, handheld micro-shake |
| 2 Normal | 3-7s | One detail that feels "off" | Cut to close-up of the detail |
| 3 Escalate | 7-13s | Second and third sign | Quick cuts 1-2s, push-in each |
| 4 Turn | 13-18s | Reveal / twist | Freeze 0.3s, sound drop to silence |
| 5 Landing | 18-22s | 1-line text or loop back to frame 1 | Cut to opening frame |

## 3. Shot Language for "First Person"

- **Over-the-shoulder** and **hand-held POV** shots sell the camera as eyes. Stabilize only 50% (leave natural sway at 1.5-2 px/frame amplitude).
- Add **micro-breathing** zoom: slow 1.00 -> 1.03 over 6-8s, then reset on cut.
- **Look-down shots** (hands, feet, floor) at the turn - instant immersion.
- Match cut on **shape**: door frame -> mirror -> phone screen.
- Keep 2-4 s shots in act 1, drop to 1-2 s in escalation, hold 3-4 s on the turn.

## 4. Sound Design

- Room-tone + 1 ambient bed (rain, city hum, fridge low hum) at -34 to -30 LUFS.
- **Silence beat**: drop all sound for 0.4-0.8s at the turn. It does more than any sound effect.
- One sub-drop (`40-60 Hz` sine boom, 0.6s) on the turn; one riser 1.2s leading into it.
- If a heartbeat is used, 60-90 BPM, duck it under dialogue.
- POV voiceover (optional): close-mic, -16 LUFS, 1.8-2.2x compression, slight low-mid boost at 150-300 Hz for warmth.

## 5. Text and Typography

- POV header persistent at top; story text appears as **subtitle-style lines** (max 5-7 words) in the lower third at `y = 66%-74%`.
- Emotion beats: one word on screen larger, italic serif or hand-script font (e.g. a serif like Playfair / Cormorant, or Persian Nastaliq for emotional lines).
- Time stamps in story ("2:47 AM") as small monospace, top-left.
- Keep text color palette to 2 colors: off-white `#F4EBDD` + one accent `#E5B94C` / muted red `#B3413A`.

## 6. Loop Ending

For a looping ending, the last frame must be visually close to frame 1 and the last line must read like the start of the first line. Trim final 2-4 frames so cut to frame 1 is less than 1 frame of mismatch. Verify by exporting and pressing repeat: if the loop is visible, tighten.

## 7. Script Templates

**Relatable job POV (30s):**
"POV: you're a freelance editor at 11pm. Client: 'just one small change'. You: 'sure'. The change: new music, new captions, 4K, and 'can it be less... like that?'. You open the file: 42 layers. You --- (cut) --- still export at 12:14am. POV: it happens again tomorrow."

**Mundane horror (18s):**
Frame 1: hallway. "POV: you live alone". 4s: the door was open. 8s: footprints. 12s: silence. 15s: "maybe it was the wind" - cut back to open door. Loop.

## 8. Anti-Patterns

- POV text too long (3 lines) - viewer reads instead of watching.
- Over-stabilized gimbal footage - feels like a drone, not eyes.
- Explaining the twist in text after showing it.
- Generic stock B-roll with no story-specific detail.
- Cartoonish horror sound effects (stock scream, cymbal) - cheapens.
- Ending with a hard fade to black; cut directly for the loop.

## 9. QA Checklist

1. POV text visible by frame 1, readable on mute.
2. Situation understood without sound.
3. One clear "off" detail by 7s; escalation visible before the turn.
4. Silence beat at the turn implemented.
5. Last frame offsets to within 1 frame of frame 1 if looping.
6. All text clears top 8% status bar and bottom 20% UI.
7. Master -14 LUFS / -1 dBTP; ambience continuous.
