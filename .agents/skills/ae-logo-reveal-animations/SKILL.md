---
name: ae-logo-reveal-animations
description: Designs clean After Effects logo reveals (mask draw, shape build-on, particle assembly, light sweep, 3D rotate-in) with correct timing, easing and an end-hold rule. Use for brand stings, channel intros and video end cards.
---

# AE Logo Reveal Animations

A logo reveal is **under 3 seconds**: anticipation (0-0.4s), reveal (0.4-1.4s), settle + hold (1.4-2.8s). One idea per reveal - pick a single mechanic and execute it precisely.

## 1. Choose by Logo Type

| Logo type | Best mechanic | Duration |
| --- | --- | --- |
| Monogram / lettermark | Mask draw + scale settle | 1.5-2.0s |
| Wordmark | Per-letter stagger rise + tracking-in | 1.8-2.4s |
| Icon + wordmark | Icon builds (shape layers) then wordmark slides in | 2.0-2.6s |
| Emblem / crest | 3D rotate-in with soft light sweep | 2.0-2.6s |
| Abstract mark | Particle assembly + line snap | 2.0-3.0s |

## 2. Mask-Draw Reveal (the cleanest)

1. Import vector (AI/EPS) as Composition (retain layer sizes), or trace with the pen.
2. For each letter/shape: add `Stroke` -> `Trim Paths` (on the shape path) or use a mask with `Mask Feather 0`.
3. Keyframe `End` 0 -> 100 with ease-in-out (60-70% influence); stagger letter starts by 2-4 frames at 30 fps.
4. After the draw completes, crossfade in the filled logo: filled layer opacity 0 -> 100 over 4-6 frames; then stroke fades 100 -> 0.
5. Add a 0.2-0.4s settle: scale 103% -> 100% with ease-out.

## 3. Shape Build-On (icon + wordmark)

- Build the icon from primitive shapes (circles, rounded rects) matching the real logo geometry exactly (import the vector, use it as a reference layer at 100% then disable).
- Animate each piece from a nearby offset (20-50 px) with rotation 8-15° -> 0 and scale 0 -> 100.
- Stagger: pieces 2-3 frames apart, total build <= 0.8s.
- Wordmark slides in from the side (x +30 -> 0) with opacity 0 -> 100, starting 4-6 frames before the icon settles.
- Add a 1-2 frame `Glow` overshoot (radius 8 -> 0) on the moment the icon closes.

## 4. 3D Rotate / Emblem

- Enable 3D on the logo, set `rotateY` -90 -> 0 over 0.7-1.0s with Ease Out (80% influence), `rotateX` 6 -> 0.
- Camera: 35-50 mm, distance enough that perspective is gentle (not fisheye).
- Light: a `CC Light Sweep` or a gradient bar moving across the face at the settle frame (opacity 30-50%, 0.3s), plus slight black drop shadow (distance 20-40, blur 30-50, opacity 35%).
- A ground reflection (flipped copy, 15-25% opacity, gradient mask fade) sells luxury; keep it soft.

## 5. Timing Keyframes (30 fps, wordmark)

| Frame | Event |
| --- | --- |
| 0 | Background in (or already visible); logo pieces at 0 |
| 0-12 | First letter/icon draws in (ease-in-out) |
| 4-24 | Remaining letters staggered 2-4f |
| 22-28 | Fill crossfade + scale settle 103 -> 100 |
| 26-34 | Specular sweep across |
| 34-70 | Hold (>= 1.2s) |
| 70-76 | Optional fade out (if a sting) |

## 6. Sound

- One soft whoosh at the start (0.3-0.5s), one clean impact/bell on the settle frame (peak -8 dBFS), tail reverb <= 1.2s.
- No music under a 2s sting; or a single note that resolves.
- Master: -14 LUFS, -1 dBTP for social; -16 LUFS for a broadcast sting bed.

## 7. Delivery Specs

- Render with alpha: ProRes 4444 or PNG sequence (transparent), plus a black-background MP4 version for previews.
- Comp size: 1920x1080 @ 30 or 60 fps; also render 1080x1920 and 1080x1080 variants (center the logo, scale to 70-80% width).
- Keep the end frame >= 1.2s hold; the last frame should be the final logo (no partial state).

## 8. Anti-Patterns

- 5-second reveals with 3 mechanics (draw + particles + lens flare + 3D + glitch).
- Bouncing logo with cartoon squash & stretch.
- Lens flare in bright white behind text (unreadable).
- Logo distorted because it was retyped in a different font instead of importing the vector.
- Animating while a placeholder font substitutes.
- Fade-from-black hold over 0.6s at the start.
- No hold at the end (the logo vanishes before the viewer reads it).
- Neon glow on a luxury brand.

## 9. QA Checklist

1. Vector logo imported intact; letterforms match the brand file exactly.
2. One mechanic only; total <= 2.6s with >= 1.2s end hold.
3. All animations ease-in-out or ease-out (no linear keys).
4. Specular/glow subtle and short.
5. Alpha render check: edges clean, no white matte fringe.
6. All three aspect variants rendered where needed.
7. Sound hit on the settle frame; -14 LUFS; no clipping.
8. Brand colors exact hex (eyedropper from the official file).
