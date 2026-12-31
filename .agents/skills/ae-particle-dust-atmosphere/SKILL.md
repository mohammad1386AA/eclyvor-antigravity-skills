---
name: ae-particle-dust-atmosphere
description: Adds realistic dust, sparkle and floating-particle atmosphere in After Effects using CC Particle World / Particular-free native methods - depth layers, drift speed, DOF blur, light response and render cost. Use for cinematic title sequences, drama and product mood.
---

# AE Particle Dust & Atmosphere

Atmospheric dust sells **depth and air**. Done right it's nearly invisible: soft, slow, out of focus, varied in size, and lit by the scene. Done wrong it's "snow globe" confetti.

## 1. Native AE Method (no plugins): CC Particle World

- Solid layer (comp-sized) -> `Effect > Simulation > CC Particle World`.
- Presets/values for floating dust:

| Parameter | Value | Notes |
| --- | --- | --- |
| Birth Rate | 0.08-0.2 | slow, sparse |
| Longevity (sec) | 4-9 | long, drifting |
| Producer Position | X 0..1 spread, Y 0.2..0.9, Z 0..1 | fill the whole volume |
| Physics: Animation | Twirly or Fractal? Use `Direction` slow; Velocity 0.01-0.05 | almost still |
| Gravity | 0.00-0.02 (slight down) or -0.01 (rise in light) | - |
| Particle Type | Faded Sphere or Bubble | - |
| Birth Size | 0.005-0.02 | small |
| Death Size | 0.01-0.03 | slight growth |
| Opacity Map | Fade in/out (bell) | soft ends |
| Color | warm `#FFE6C2` or match scene light | - |
| Max Opacity | 30-60% | never 100 |
| Blending | Screen or Add at low opacity | glow-like |

- **Depth**: duplicate the solid 3x, scale 100/140/200% with opacity 100/60/30 and a Gaussian Blur 0/4/12 px. The blurred "near" layer is what makes it cinematic.

## 2. Alternative: CC Snow / Fractal Noise / Trapcode Particular

- **Fractal Noise** (Low contrast): a 50-100% solid with Fractal Noise -> `Sub Sample`, high contrast `100-160`, brightness `-20`, transform scale 200-400%, offset keyframed slowly; blend `Screen` at 8-20%. Good for fog, not individual dust.
- **Particular** (paid): emitter box, velocity 0-2, particle size 0.5-2, `Turbulence Field` 10-30, `Death` after 4-8s, DOF blur.
- **Stardust** (free plugin) can also do it; same settings.

## 3. Speed and Motion Feel

- Drift: 4-12 px/s on screen (nearly imperceptible). Too fast reads as snow or flies.
- Slight upward bias (-0.005 gravity) makes dust feel lit from below, "rising in a sunbeam".
- Add a slow **turbulence** (not linear motion) so particles swirl rather than translate: CC Particle World's `Physics > Twirly` with low influence, or Particular's Turbulence Field with evolution 0.2-0.5.
- Foreground particles larger (15-40 px blur radius), background tiny and sharp (1-3 px).

## 4. Lighting Interaction

- Color particles from the scene's key light (sample it; warm for sunset, cool blue for night, `#E5B94C` gold for luxury).
- Add `Glow` on the particle layer (threshold 70-90%, radius 20-60 px, intensity 0.2-0.5) so they bloom when they cross highlights.
- For sunbeam dust: mask a light-ray shape from the window, multiply the particles by that mask (use it as an alpha matte so dust is only visible in the beam).
- Optional: `CC Light Sweep` on the particles precomp for slow shimmer.

## 5. Layer Order and Compositing

```
[graded footage]
  ├─ [far dust]    Screen 20-30%, blur 1-2 px
  ├─ [mid dust]    Screen 30-45%, blur 4-8 px
  ├─ [near dust]   Screen 20-30%, blur 12-20 px
  ├─ [fog layer]   Fractal Noise, Screen 8-15%
  └─ [grade]       final adjustment (contrast/curve, grain)
```

- Add a subtle vignette after particles so the edges recede.
- Add film grain **after** particles (so dust stays smooth, grain stays uniform).

## 6. Budget and Performance

- CC Particle World is CPU-cheap; keep **max particles <= 300-600** per layer. Duplicating the layer 3x multiplies cost - pre-render the particle pass to a transparent QuickTime/PNG sequence and loop it.
- Turn off motion blur unless there is camera movement (particles don't need it).
- Render particles as a separate pass so you can adjust opacity in the edit.

## 7. Sound Pairing (if any)

- Dust is visual; the matching sound is **room tone + a very quiet airy noise** (high-passed pink noise at -40 LUFS) plus maybe one distant chime.
- Don't add sparkle SFX on dust particles.

## 8. Anti-Patterns

- 100% white dots at full opacity (looks like confetti/snow).
- Birth rate high (sparkle storm).
- All particles the same size and focus (flat).
- Dust moving in a straight line or falling like rain with gravity 0.5+.
- Particles on top of text (kills legibility) - put them behind titles.
- Particles on a bright white scene (invisible, wasted render).
- Adding dust to every scene (dilutes the effect).
- Un-clamped `Max Opacity` blowing highlights with Add blending.

## 9. QA Checklist

1. Particle count: max ~300-600 per pass; sparse enough that you can count them.
2. Three depth layers with blur 0-2 / 4-8 / 12-20 px.
3. Max opacity 30-60%; blending Screen/Add.
4. Color sampled from the scene's light; glow subtle.
5. Motion 4-12 px/s with turbulence (not linear).
6. Particles behind titles; legibility unchanged.
7. Pre-rendered pass if 3D/camera involved; render time acceptable.
8. Final grade + grain applied after particles.
