---
name: ae-camera-rig-3d-parallax
description: Builds 3D parallax scenes in After Effects - 2.5D photo parallax from a single image, camera rigs with null controllers, depth separation, DOF, and Z-space text layering. Use for documentary motion, photo montages, title sequences and site-like product showcases.
---

# AE Camera Rig & 3D Parallax

Parallax comes from **real Z separation** plus **camera travel**. A single photo becomes a 3D scene when you cut it into 3-5 depth planes, spread them in Z, and move the camera sideways or push into the scene.

## 1. From a Still Image in 10 Minutes

1. Duplicate the image 3-5 times; on each copy, keep only one depth plane with masks (foreground subject, midground objects, background, sky).
2. Fill the masked-out area with content-aware fill on the background plane (so gaps show background, not transparency).
3. Enable 3D on all layers. Set layer positions and scale so the original arrangement looks identical from the camera at the current view.
4. Spread Z: background `Z = +2500`, mid `+1200`, subject `+400`, foreground `-300`. Use `Scale` to compensate (`Scale ≈ originalScale × (cameraZ - Z) / cameraZ` or just eyeball against a reference).
5. Parent layers to a `Parallax_CTRL` null (3D) that has a Slider `Depth` and a `Position X` you'll animate; move the camera, not the layers, for the final move.
6. Add `Camera` (50 mm for natural perspective; 28-35 mm for dramatic), set `DOF` on with aperture f/2.8-4, focus distance on the subject.
7. Animate camera position X from -200 to +200 (or push Z from -1200 to 0) over 4-8s with ease-in-out; keep it slow (parallax 4-10 px shift between foreground and background per frame is plenty).

## 2. Camera Rig Setup (controllable)

- Create `CAM_ROOT` null (3D) at comp center. Parent the camera to it.
- Create a `CAM_RIG` null parented to `CAM_ROOT` at the camera's position; parent the camera's **Point of Interest** to a `FOCUS` null.
- Controls (Sliders on `CAM_RIG`): `Pan X` (deg), `Tilt Y` (deg), `Dolly Z` (px), `Push In`, `Shake`.
- Expressions on camera Position: `thisComp.layer("CAM_RIG").transform.position + [0,0,thisComp.layer("CAM_RIG").effect("Dolly")("Slider")]`.
- For shake: add `wiggle(0.6, 6)` to CAM_ROOT position only - never to individual layers.

## 3. Depth and Scale Rules

| Plane | Typical Z | Scale comp. | Blur (DOF) |
| --- | --- | --- | --- |
| Sky / far background | 2500-4000 | 100-120% | 4-8 px |
| City / room background | 1200-2000 | 100-115% | 2-4 px |
| Midground objects | 400-900 | 100-110% | 0-1 px |
| Main subject | 0-400 | 100% | 0 (in focus) |
| Foreground (leaves, frame) | -200 to -600 | 110-150% | 8-15 px |

- Rule: layer scale must match Z or the image "swims" when the camera moves. Use a reference camera position and compare with the original framing.
- Text layers: put them at whatever Z gives the desired parallax; for a title that lives in the world, Z = 500-800; for a foreground title, Z = -200 with 10% scale-up.

## 4. Lighting and Atmosphere

- `Lights`: one Ambient (10-20%), one Directional/Spot for edge (intensity 60-120%, color warm `#FFE7C4`).
- `Material Options`: enable `Accepts Lights` on layers that need shading; `Casts Shadows` only on the foreground layer (shadows cost render time).
- `CC Light Rays` / a soft glow on the background sun area (opacity 20-40%).
- A dust/particle layer at Z = 200-600 moving slowly (see `ae-particle-dust-atmosphere`).
- Fog: a solid with `Fractal Noise` + low opacity (5-12%) between far planes.

## 5. Performance

- 3D layers + DOF + lights = slow render. Use `Draft 3D` for layout, final `Classic 3D` for output; render with `Multi-Frame Rendering` on.
- Pre-render static background planes into one plate.
- Set `Collapse Transformations` on vector layers that need crisp scaling; avoid on raster layers.
- Keep DOF blur radius <= 30 px; larger kills render time and looks mushy.

## 6. Camera Moves (pick one per scene)

1. **Slow push-in** 5-8s: Z -800 -> 0 with ease-in-out; subject stays sharp.
2. **Lateral slide** 4-6s: X -250 -> +250; parallax maximum.
3. **Rise/fall**: Y +120 -> -120; good for cityscapes and vertical subjects.
4. **Orbit** 4-6s: rotate camera rig Y ±4-6° around the subject (true 3D only if layers have depth).
5. **Focus pull**: animate DOF Focus Distance from background to subject over 0.8-1.2s.

Never combine push + orbit + tilt in one 5s move; it looks like a drone on a sugar rush.

## 7. Anti-Patterns

- Flat image duplicated in Z without scale compensation (edge of image shows; size changes).
- Parallax on a layer with no mask fill (transparent gaps show through).
- Too many Z planes (10+) - looks like cardboard cutouts.
- Camera shake on individual layers (they move differently; breaks the world).
- DOF radius 50 px+ (blurry mush, huge render time).
- Fast moves (a 1s push is a jump-scare, not a dolly).
- Text and image planes intersecting (clipping).
- Forgetting to mask the camera-crop at the edges where the background doesn't reach.

## 8. QA Checklist

1. Original framing reproduced when the camera is at Z=0 (reference frame matches).
2. Scale compensation per plane verified by moving the camera and checking edges.
3. Gaps filled with content-aware background; no transparent holes.
4. Camera move duration 4-8s, ease-in-out.
5. DOF focus on the subject; blur radius <= 30 px.
6. Lighting: no blown-out white planes; consistent direction.
7. Render time: pre-render or Optimize if > 10 min for 10s at 1080p.
8. Text layer Z/scale parallax reads correctly (foreground text moves most).
