---
name: blender-lighting-studio-setup
description: Sets up studio lighting rigs in Blender for product, portrait and abstract 3D - three-point lighting, area light sizes and power, HDRI usage, light linking, contact shadows and look-dev checks. Use when a 3D render looks flat, noisy or "CG".
---

# Blender Studio Lighting Setup

Lighting is **shape, separation, and surface**. Three ingredients: a big soft key that wraps around the form, a negative fill or far-side falloff for shape, and a bright rim to separate the subject from a dark background.

## 1. The Base Three-Point Rig (product/portrait)

| Light | Type | Size (distance 1 m) | Power | Angle |
| --- | --- | --- | --- | --- |
| Key | Area | 60-100 cm | 300-600 W | 40-50° from camera axis, 30-45° elevation |
| Fill | Area | 80-120 cm | 15-35% of key | -40 to -60° opposite, lower |
| Rim | Area strip (10x80 cm) | - | 150-400 W | 120-150° behind, slightly above |
| Background | Area / Emission plane | 100 cm | 50-150 W | behind subject, aimed at backdrop |

- With **cycles**, use `Power` in Watts; with **Eevee**, the same numbers work reasonably but check exposure.
- For softer light: double the light size and double the distance (inverse-square law): 2x distance = 1/4 power.
- Use `Spread` (180° default) on area lights to narrow the beam for accents.
- Viewport: press `Shift+Z` for rendered preview with `Rendered` shading mode.

## 2. Light Placement in Numbers

- Key height: 30-40% above the subject's center; horizontal angle 45° from the camera (classic Rembrandt-ish).
- Rim: directly opposite the key, 135° behind; height slightly above the subject, pointed down 10-20°.
- Fill: close to the camera on the opposite side, at the subject's eye height, 1.5-2x the key's distance.
- Background light: make the backdrop 0.5-1.5 stops brighter than the key-lit subject for dark-on-dark separation, or use a gradient (a `Gradient Texture` in the world/backdrop material feeding emission).
- Use a `Light` object's `Settings > Radius`? (only for point/spot; area lights use Size.)

## 3. HDRI and Environment

- `World > Surface > Environment Texture` (studio HDRI); Strength 0.3-0.8 for fill; rotate `Mapping > Rotation Z` so the bright part of the HDRI lands where the key should be.
- For product on white: HDRI alone + a plane below with a white diffuse, plus area strips for crisp specular lines.
- For dark luxury: HDRI strength 0.05-0.2 (just enough for metal reflections), then rely on area lights.
- Use `Light Path > Is Camera Ray` to make the HDRI visible to camera but not too bright for lighting (Mix with a Dark background).
- Eevee: enable `Raytracing` for reflections; screen-space reflections won't show the HDRI behind the camera - use reflection probes (`Light Probe > Reflection Cubemap`) or switch to Cycles.

## 4. Shaping the Background

- Seamless backdrop: dark matte `#0B0B0D` with roughness 0.7-0.9 (not pure black, needs slight gradient).
- Add a soft "spotlight" gradient on the backdrop (an `Emission` plane or a spot light pointed at the background) - centered behind the product, intensity falling off to edges.
- A colored rim on the backdrop (deep blue `#0E1A24`, gold `#1E1608`) creates depth with zero extra objects.
- For white-on-white: add a 1-2 px light gray edge via rim light or a subtle shadow (contact shadow from a plane below).

## 5. Contact Shadows and Grounding

- Always have a ground plane catching the subject's shadow: `Shadow Catcher` (Cycles Object Properties > Visibility > Shadow Catcher) for compositing on a plate.
- The shadow's softness comes from light size: larger area light = softer penumbra.
- Add a subtle **ambient occlusion** (shader: mix with `Ambient Occlusion` node in the material's base color multiplier at 0.1-0.3) to deepen crevices.
- For floating products (no ground): add a soft `Blob shadow` (radial gradient plane) 10-20% opacity underneath.

## 6. Look-Dev Checks (do these every time)

1. Squint test (or a black-and-white `Exposure` view): is the form readable? Is there a clear light-to-shadow transition?
2. Histogram/exposure: no clipped highlights (waveform) - use `AgX` with `Exposure` +0.2 to +1.0 as needed.
3. Check the reflection lines on metal: they should be clean vertical/horizontal strips.
4. Check noise: glass/metal corners are the noisy spots - raise samples or add a light path bounce limit tweak.
5. Compare with the reference photo/board side by side at 100%.

## 7. Render Settings That Respect the Lights

- Cycles: `Max Bounces` 8-12 total, transmission 8-12 for glass, glossy 4-6; `Clamp Indirect` 10-20 to reduce fireflies.
- Denoise: OpenImageDenoise (albedo + normal) - keeps texture detail.
- Color Management: `AgX` with `Medium High Contrast` or `Punchy`; `Look` at 0-0.3.
- Eevee Next: Shadows ON, Raytracing ON, GTAO 0.5-1.0, Samples 64-128.

## 8. Anti-Patterns

- Single point light from the camera (flat, hard shadows, "flash photo").
- Pure black world + no rim (subject merges with the background).
- Bloom/glare over the whole frame instead of the highlights only.
- HDRI strength 2.0+ (washes out all your light shaping).
- Light size tiny at distance (hard, digital-looking shadows).
- White background blown to 255 (product edges vanish); keep 235-245.
- Light linked wrong in Eevee (no reflections) vs Cycles (unexpected bounce).
- Never checking a still before rendering the animation (noise/exposure surprise).

## 9. QA Checklist

1. Key/fill/rim present; fill 15-35% of key.
2. Squint test: form readable, clear light-to-shadow transition.
3. Background separated from the subject (gradient/rim), no horizon line.
4. No clipped highlights (exposure checked with scopes).
5. Metal shows clean strip reflections; glass shows transmission + rim.
6. Contact shadow present (shadow catcher/blob) for grounded objects.
7. Cycles: samples >= 128, denoise on, transmission bounces >= 8.
8. A still at 100% zoom has no fireflies/noise patches.
