---
name: ae-liquid-transitions-morph
description: Builds fluid liquid transitions and shape morphs in After Effects - shape-layer metas, mask path animation, turbulent displacement, gooey merge, and liquid wipe between scenes. Native AE techniques with exact param values.
---

# AE Liquid Transitions & Morphs

Liquid looks organic because **edges merge and stretch** instead of cutting. You need three ingredients: a shape that changes path smoothly, a gooey merge (blur + levels + matte choke), and a slight turbulence so the edge isn't a geometric blob.

## 1. Gooey Merge (native, no plugins)

1. Create the shapes (circles/ellipses) in a SHAPE layer, or separate shape layers.
2. Add an adjustment layer (or precomp all shapes) applying:
   - `Effect > Blur & Sharpen > Gaussian Blur` radius **20-30 px** (at 1080p),
   - `Effect > Channel > Simple Choke` (or `Matte Choke`) amount **8-14**? Use this instead: `Effect > Stylize > Roughen Edges`? No.
   - Gooey = blur -> **Levels** with Input White ~**70-80** and Input Black ~**10-20** (this hardens the blurred alpha into a merged metaball edge).
3. On the precomposed shapes, add `Effect > Distort > Turbulent Displace`:
   - Amount **8-25**, Size **40-90**, Offset evolving over time (0.5-1.5 rev/s) with `Evolution` keyframed.
4. Use this precomp as a **luma matte** for the incoming scene (Matte = Alpha or Luma inverted as needed).

## 2. Liquid Wipe Between Scenes (recipe)

```
Scene A (bottom)
Scene B + [liquid matte precomp via Set Matte / Track Matte]
  └─ matte precomp: shape expanding from the transition origin
       + Gaussian Blur 24 px
       + Levels (white 76, black 14)
       + Turbulent Displace amount 14, size 60
       + Fast Box Blur 1-2 px to anti-alias
```

- Animation: the matte shape scales 0 -> 180% over **14-20 frames** with ease-in-out, starting from the focal point of the cut (a hand, an eye, a wheel).
- Add a **chromatic rim**: duplicate the matte, scale 102-105%, fill with the accent color `#E5B94C`, `Screen` at 20-40% opacity for 4-6 frames at the transition peak.
- Add a final 2-frame motion blur (enable comp motion blur with shutter 180°).

## 3. Shape Morphs (icon -> icon, logo shapes)

1. Convert both shapes to a **single path with the same number of vertices** (use `Create nulls from paths` or manually add points with the Pen tool).
2. Keyframe `Path` from A to B with **ease-in-out 60/60** over 12-20 frames.
3. Keep vertex order consistent (clockwise from the same anchor point) or the shape twists.
4. Use `Path > Reverse` if one shape's direction is reversed.
5. For multi-shape morphs, do it in a sequence: A collapses (scale to 0 at center) while B expands (scale 0 -> 100) - a "swap morph" hides vertex mismatch.

## 4. Liquid Text and Type Reveal

- Text -> `Create Shapes from Text` -> on each letter path, apply a `Turbulent Displace` (amount 10-20, size 30-60) with evolution animated.
- Reveal with a mask wipe that follows a wave (`Mask Expansion` or a path animated with ease).
- For a "melt" exit: Turbulent Displace amount 0 -> 100 over 10-14 frames + opacity to 0 over the last 4.

## 5. Color and Light for Liquid

- A liquid transition should carry one **accent color** (brand or scene highlight) at 15-35% opacity through the rim, not full-saturation white.
- Add a soft `Glow` (threshold 60-80%, radius 20-40 px, intensity 0.3-0.5) on the matte's edge to make it feel wet.
- Reflections: a displaced, blurred copy of the incoming scene at 10-20% `Screen` on the liquid edge (optional).

## 6. Timing and Sound

| Transition size | Duration | Curve |
| --- | --- | --- |
| Small accent (word reveal) | 8-12 frames | ease-out |
| Scene wipe | 14-22 frames | ease-in-out |
| Big hero morph | 20-30 frames | ease-in-out + slight overshoot 102% |

- Sound: a soft water "bloop/whoosh" 0.3-0.6s, low-passed sweep (400 Hz -> 2 kHz), peak -12 dBFS; one per transition.
- Don't stack a glitch + liquid on the same transition.

## 7. Anti-Patterns

- Hard-edged matte (no blur/levels goo -> looks like a PowerPoint shape wipe).
- Turbulent displace size too small (edge shimmers like TV static) or too big (looks like a blob monster).
- Every transition in the video being liquid (fatigue).
- Liquid wipe slower than 30 frames (the viewer waits).
- Morphing paths with different vertex counts (twisted, glitchy shape).
- Full-white liquid flash (hard on the eyes, looks cheap).
- Forgetting anti-aliasing (jagged edges on the matte).
- Animating `Evolution` linearly so the liquid "flows" at constant speed (use eased evolution).

## 8. QA Checklist

1. Matte edges are soft and merged (blur + levels), not geometric.
2. Turbulent amount 8-25, size 40-90; evolution eased.
3. Transition duration 14-22 frames; ease-in-out.
4. Accent rim subtle (<= 35% opacity) and only 4-6 frames.
5. Motion blur enabled at 180° shutter.
6. Liquid transitions <= 3 per 30s; alternated with hard cuts.
7. Matched sound (soft whoosh) on the peak frame.
8. Still frames at 25%, 50%, 75% of the transition look intentional and clean.
