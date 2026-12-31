---
name: whip-pan-match-cut-craft
description: Builds whip-pan transitions and invisible match cuts - direction-matching motion blur, 4-8 frame pan timing, color/form matching for match cuts, and which transitions read as amateur. Use for seamless scene jumps, travel montage and high-energy edits.
---

# Whip-Pan & Match-Cut Craft

A great transition **hides itself**. Whip pans and match cuts work when motion direction, speed and the first frame of the next shot all agree. Get the direction wrong and it reads as a random blur.

## 1. Whip Pan Recipe (the 6 elements)

1. **Exit motion**: the outgoing shot's last 4-8 frames whip in the travel direction at 15-30 px/frame.
2. **Blur strength**: horizontal directional blur 30-60 px (or a 180° motion blur); higher for faster pan.
3. **Travel frames**: 3-6 frames of near-full blur (the "whip"). Longer than 8 frames feels slow.
4. **Enter motion**: the incoming shot starts whipped and snaps to focus in 4-6 frames.
5. **Whoosh**: 120-220 ms band-passed noise sweep, peaking 1-2 frames before the blur peak.
6. **Cut on a beat**: drop the whip so the *sharp* incoming frame lands on the beat.

Same-direction rule: exit direction = enter direction (right -> right). Reversing direction mid-whip looks like a camera error.

## 2. Creating a Whip Pan from Static Footage

If you have no pan shot, fake it:
- Scale the clip to 130-150% and animate `position X` from 0 -> -35% over 5 frames with `directional blur` (horizontal, 40 px), then cut.
- Add a 2-frame zoom punch (1.05) at the whip's start to sell the acceleration.

FFmpeg directional blur whip (last 6 frames, 30 fps = 0.2s):

```bash
ffmpeg -i shot.mp4 -vf "scale=1500:2667,crop=1080:1920:x='if(gte(t,1.8),(t-1.8)/0.2*420,0)':y=0,boxblur=luma_radius=0:chroma_radius=0" -c:a copy whip.mp4
```
Follow with `boxblur=20:1:10:1` (horizontal-only blur on the luma radius 20 and chroma 10) on the last 2 frames via a split + time-gated overlay for full effect.

## 3. Match-Cut Types

| Match type | How to find it | Example |
| --- | --- | --- |
| Shape match | Same silhouette/geometry | Wheel -> clock face, ring -> moon |
| Position match | Subject at the same x/y in both shots | Person center -> person center |
| Motion match | Same vector/direction of movement | Hand opening door -> car door opening |
| Color match | Same dominant color block | Red dress -> red neon |
| Sound match | Same rhythm trick (J/L cut) | Knock -> typing |
| Action match | Cut on the completion of an action | Pour finishes -> glass lands |

Match-cut rule: the object's **center point** must land within 5% of frame in both shots, and the movement direction must be continuous.

## 4. Timing Table (30 fps)

| Frame | Event |
| --- | --- |
| 0 | Outgoing sharp |
| 1-3 | Accelerating blur, whoosh starts |
| 4-7 | Peak blur travel (cut happens inside here, at frame 5-6) |
| 8-10 | Incoming decelerating blur |
| 11-12 | Incoming sharp on beat |

At 60 fps double the counts (8-14 frame travel) but keep the same real duration (130-230 ms).

## 5. Audio Design for Transitions

- Whoosh: 150-250 ms, band-pass sweep 400 Hz -> 4 kHz (or reverse), peak at -10 dBFS under dialogue.
- Optional low thump (60-80 Hz, 80 ms) on the sharp frame for impact.
- Cut the ambience at the same frame as the picture; don't carry the old room tone across.
- Keep the music continuous; never restart the track at a transition.

## 6. When NOT to Use a Whip

- After a dramatic line where the silence is the point.
- On dialogue scenes (breaks continuity of the conversation).
- Back-to-back (two whips within 2s feels like a slideshow).
- Into a slow, calm shot (the kinetic mismatch is jarring).

## 7. Anti-Patterns

- Reversed directions (right exit, left entry).
- A default cross-dissolve or "film burn" transition in a modern edit (reads 2012).
- Blur that is not directional (a zoom-blur whip looks like a mistake).
- 12-frame whips (drags; 5-8 frames is the sweet spot at 30 fps).
- Whoosh continuing for 0.5s after the cut.
- Match cut where the object jumps out of position (breaks the illusion instantly).
- Whip into a black frame.

## 8. QA Checklist

1. Exit and entry directions match.
2. Blur is directional/horizontal and peaks for only 2-4 frames.
3. Cut lands inside the peak blur; sharp frame on beat.
4. Whoosh peaks 1-2 frames before blur peak, ends by the sharp frame.
5. Ambience cut at the same frame.
6. Match-cut object within 5% of the same frame position and similar scale.
7. No whip in the last 3s of the video.
