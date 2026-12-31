---
name: ae-speed-graph-easing-curves
description: Explains and applies the After Effects Graph Editor - value vs speed graphs, influence/temporal handles, the standard easing library (ease-out, ease-in-out, expo, back, spring bounds) with exact handle numbers. Use for professional motion timing in UI, titles and transitions.
---

# AE Speed Graph & Easing Curves

In AE, the **Value Graph** shows change, the **Speed Graph** shows velocity. Most amateur motion is linear or a one-click Easy Ease; pro motion picks a curve by *how the thing should feel* (snappy UI = ease-out; physical object = ease-in-out; arrival = small overshoot).

## 1. Reading the Graph Editor

- Select keyframes -> right-click -> `Keyframe Velocity` (this is where exact numbers live):
  - **Influence** = how far the curve's handle stretches (as % of the gap to the next key).
  - **Speed** = slope at the key (higher = faster leaving/arriving).
- Speed Graph: a horizontal line = constant velocity; a hill = ease-in at the start, ease-out at the end; a flat shelf = hold.
- Rule: `Speed` on Out key of keyframe A and In key of keyframe B are independent. For "ease out" set the **In key** speed 0 with 75-85% influence and the **Out key** speed 0 with 15-25% (fast start).
- To zero a speed without handles: hold Ctrl (Win) / Cmd (Mac) and drag the handle; or tick `Keyframe Velocity` and type 0.

## 2. The Standard Library (copy these numbers)

| Feel | In influence | In speed | Out influence | Out speed | Use |
| --- | --- | --- | --- | --- | --- |
| Ease-Out (fast start) | 15% | 0 | 85% | 0 | UI elements entering, text rising |
| Ease-In (slow start) | 85% | 0 | 15% | 0 | Elements exiting, falling away |
| Ease-In-Out | 60-65% | 0 | 60-65% | 0 | Camera moves, page transitions |
| Expo-Out (very snappy) | 5% | 0 | 95% | 0 | Logo settle, pop-in |
| Expo-In | 95% | 0 | 5% | 0 | Dramatic exits |
| Anticipation + overshoot | 30% | 0 -> 110% peak | 70% | 0 | Playful pops (use Value Graph) |
| Hold | - | - | influence 0 | 0 | Freeze/step |

Note: for ease-out, the *first* key (the starting key, its Out side) carries the high influence and the destination key (In side) carries low influence? AE exposes In/Out per key: set the **start key's Out influence to 80-85%** and the **end key's In influence to 15-20%** -> velocity high at start, flat at end.

## 3. Converting Linear Keys

1. Select all keys on the property, open the Graph Editor (Shift+F3).
2. Right-click key -> `Easy Ease` (gives ~33% influence in/out) as a starting point, then drag handles.
3. For text/UI: select the keyframe -> right-click -> `Keyframe Velocity` -> type values from the table above.
4. Use `Keyframe Assistant > Ease Out`? Not available - use `Easy Ease Out` in the Graph Editor right-click menu.

## 4. Value Graph for Overshoot (Springs)

- Position/Scale: add a key at 100% (or 0 px offset) at frame 0, key 2 = target (108% or -8 px), key 3 = 100%/0 at +3-4 frames.
- Set the first segment to ease-out (80% out, 15% in), the overshoot segment to **ease-in-out 30/30**, and the final segment to ease-in (10% out, 80% in).
- Faster spring: reduce the overshoot frame gap (2-3 frames). Heavier object: larger gap and smaller overshoot (104%).
- For true spring, run the spring expression from `ae-expressions-toolkit` and convert to keyframes when happy.

## 5. Easing Rules by Element Type

| Element | Curve | Duration (30 fps) |
| --- | --- | --- |
| UI card appear | Ease-Out, 80% out | 10-14 frames |
| UI card dismiss | Ease-In, 80% in | 8-10 frames |
| Modal / dialog | Ease-Out + slight scale 0.96->1 | 12-16 frames |
| Text line | Ease-Out | 8-12 frames |
| Camera push | Ease-In-Out 65/65 | 4-8s |
| Speed ramp | Ease-In-Out with a sharper middle | 0.6-1.2s |
| Logo settle | Expo-Out | 10-14 frames |
| Whip / exit | Ease-In (accelerate out of frame) | 4-6 frames |

## 6. Common Timing Mistakes

- Linear keys everywhere (motion feels robotic).
- Ease-In on entrances (element creeps in slowly, feels laggy) - use ease-out.
- Ease-Out on exits (element lingers, feels sticky) - use ease-in.
- Same duration for all element types (a 1s card in / 1s card out feels like a slideshow).
- Values typed as `Speed` without `Influence` (curve still straight).
- Moving a keyframe after setting handles (reset and redo).
- Extreme overshoot on large elements (looks like a game UI).
- Easing every property the same (opacity can be linear while position eases - sometimes better).

## 7. Speed-Graph Diagnostics

- If the curve is flat at 0 for too long before the key: influence too high.
- If motion starts abruptly (vertical segment at the key): influence too low (< 5%).
- For whip motion: create a steep "S" by putting the key at 60-70% of the path (not 50%) so acceleration dominates more of the move.
- For UI "snap", the velocity should peak within the first 15-25% of the duration.

## 8. QA Checklist

1. No linear keyframes on UI/typography motion (intentional exception: opacity fades ok).
2. Entrances ease-out; exits ease-in; camera moves ease-in-out.
3. Durations match the element table (10-16f enters, 8-10f exits).
4. High-influence values typed via `Keyframe Velocity` (numbers, not eyeballed).
5. Overshoot only where playful (1.04-1.08 scale max, 4-8 px max).
6. Preview at 25% speed to check the curve; scrub the Graph Editor's speed curve to confirm the peak position.
7. Motion blur enabled for any move > 200 px or < 6 frames.
