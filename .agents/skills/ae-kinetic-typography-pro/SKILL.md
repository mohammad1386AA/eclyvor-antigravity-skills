---
name: ae-kinetic-typography-pro
description: Builds professional kinetic typography in After Effects - text animators, per-character/word reveal hierarchy, mask wipes, overshoot springs, beat-synced word timing, and readable type layout for social/ads. Covers setup, animation recipes and performance/kerning checks.
---
> **Global Taste Rule:** Always enforce root [AGENTS.md](../../../AGENTS.md) — anti-AI-slop, asymmetric human pacing, organic texture, zero template clichés.

# AE Kinetic Typography Pro

Kinetic type succeeds when **hierarchy and timing** are choreographed, not when every word animates the same way. Plan the phrase, assign one dominant animation per line, and let secondary words support with a smaller, faster motion.

## 1. Setup That Saves Hours

- One text layer per *phrase* (not per word) -> use the **Animator** system with per-character/per-word Selectors and Start/End ranges.
- Turn on **Per-character 3D** only if you need 3D rotation per glyph.
- Set Paragraph direction (RTL for Persian) before animating; do not animate a layer then flip direction.
- Create a **Timing null** with Sliders: `Start` (word index), `Length` (word count). Selector uses `Range Selector > Advanced > Start` with expression: `clamp((thisComp.layer("CTRL").effect("Start")("Slider")-1)*wordIndexStep + (time - inPoint)*speed, 0, 100)`.
- Keep text as live text until the last step; convert to shapes only to avoid font substitution on delivery.

## 2. Animator Recipes

| Effect | Properties | Selector | Curve |
| --- | --- | --- | --- |
| Word rise-in | Position Y +60 -> 0, Opacity 0 -> 100 | Range: by Units = Words, Start/End sweep 1 word | Ease High (75-85% influence) |
| Letter pop | Scale 0 -> 100 -> 105 -> 100 | Index/Offset per char | Ease Low + overshoot |
| Clip reveal | Mask Reveal (mask on text) wipe top->bottom | - | Ease out cubic |
| Typewriter | Opacity 0 -> 100 per char, Start sweep 1 char | Sequential | Linear |
| Mask wipe (block) | Text Fill Color / Source Text with a solid mask moving | - | Ease in-out |
| Tracking-in | Tracking -40 -> 0 while opacity 100 | All chars | Ease out |
| Blur-in | Gaussian Blur 24 -> 0 | Range by words | Ease out |

Stagger: 1-3 frames per character, 3-6 frames per word, 6-10 frames per line (at 30 fps).

## 3. Timing to Speech and Beat

- Mark phoneme starts on the audio layer with layer markers; offset each word's in-time 1-2 frames **before** its spoken start so it leads the eye.
- On music only: start each line on the beat, let the last word's settle overshoot land on the next beat.
- Clamp reveal animation duration: a 4-word line should be fully readable by 0.7-0.9s after it starts.

## 4. Overshoot / Spring

Use a two-key overshoot (not expression-heavy):
- Scale keys at 0f: 0% -> 5f: 108% -> 8f: 100%. Easy Ease on the last segment (ease-out), the first segment with 70% influence.
- For a true spring, expression on Scale:
```javascript
var freq = 2.2, damp = 6;  // freq 2-3, damp 5-8 for snappy UI
var t = time - inPoint;
var s = 100 * (1 - Math.exp(-damp*t) * Math.cos(freq * t * Math.PI * 2));
[value[0]*s/100, value[1]*s/100];
```
(Apply only to short beats; convert to keyframes before render.)

## 5. Layout and Hierarchy

- Max 3 type sizes in a comp: e.g. 120/64/36 px on 1080x1920.
- Line width: 8-14 characters per line on vertical; use the safe core (x 60-900).
- Leading: 0.9-1.05x font size for display; 1.3-1.4x for body.
- Tracking: +40 to +120 for uppercase display, -20 to -40 for large lowercase headlines.
- Color: one accent word per line max; use `#E5B94C` on `#0B0B0D` or `#F4EBDD` on dark.
- Contrast/toulouse: don't add a stroke + shadow + glow on the same text; pick one separator.

## 6. Rhythm Patterns (3 patterns to rotate)

1. **Domino**: words rise one after another from behind a mask, 3-frame stagger.
2. **Slam**: each line scales 130% -> 100% in 3 frames with 1-frame motion blur (enable motion blur on the comp, shutter 180°).
3. **Cascade**: lines slide in diagonally alternating direction, then a single word pops as the accent.

Never use all three in one 5s block.

## 7. Persian/Arabic Type Specifics

- Use Vazirmatn / Estedad / IRANSansX; test joining of "ی", "ک", ligatures and ZWNJ half-spaces.
- Some AE versions break RTL shaping when per-character animation is enabled. Fix: animate by **word** units or pre-shape lines in Illustrator and animate masks instead.
- Persian fonts at the same point size look smaller: multiply by ~1.08-1.12 for optical parity with Latin.

## 8. Anti-Patterns

- Animating every word with a different effect (visual noise).
- Typewriter on a hook line (slows reading at exactly the wrong moment).
- Long reveal (1.5s) on a 2-word line.
- Text exceeding safe zones / touching the frame edge.
- Tracking animation on body copy (shifts positions mid-read).
- Blur-in on small text (unreadable during most of the move).
- Default AE bevel/emboss/drop shadow presets.
- Forgetting to enable motion blur on fast moves.

## 9. QA Checklist

1. Readable at 0.5s after the line appears (check on a phone-sized preview).
2. Max 3 sizes / 2 fonts; tracking intentional.
3. Stagger: chars 1-3f, words 3-6f, lines 6-10f.
4. Accent word count <= 1 per line.
5. Motion blur enabled for fast moves; shutter 180°.
6. Persian shaping/RTL verified on the rendered frame (not just the preview).
7. No text in platform UI zones (bottom 20%, right 15%).
8. All fonts are embedded/installed on the render machine (or outlined).
