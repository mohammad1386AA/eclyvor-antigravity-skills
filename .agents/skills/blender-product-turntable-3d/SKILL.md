---
name: blender-product-turntable-3d
description: Sets up and renders a clean product turntable in Blender - camera/focal length, turntable rig, studio lighting, materials (glass, metal, plastic), render settings (Cycles vs Eevee), and PNG/MP4 output for social. Use for product spins, packaging reveals and 3D mockups.
---

# Blender Product Turntable 3D

A turntable is **a fixed camera and a rotating product under perfect studio light**. The whole quality comes from three things: a long lens (minimal distortion), soft graduated lighting, and a clean seamless backdrop.

## 1. Scene Setup

- Units: metric, scale to real product size (e.g. bottle height 18 cm) or scale 1 unit = 10 cm for easier DOF.
- Turntable rig: create an **Empty** (plain axes) at the product's center base; parent the product (and any props) to it; rotate the Empty `Z` 0 -> 360° with linear interpolation over the loop length.
- Camera: focal 85-135 mm (avoid 24-35 mm distortion), distance enough to fill 70-80% of frame height; level with the product's mid-height; `Shift Y` to pull the framing instead of tilting.
- Frame: 1:1 or 9:16 / 16:9 with the product centered, ~12% headroom, 10-12% margin.

## 2. Smooth Loop Rotation

- Rotation keyframes: frame 1 `Z=0°`, last+1 frame `Z=360°` (so the loop has no duplicate frame); set interpolation **Linear** (F-curve editor -> `T` -> Linear) for constant angular speed.
- 24 fps x 6s = 144 frames (use 145 for keys, render 1-144); 30 fps x 5s = 150.
- 360°/6s = 1.25°/frame: slow, luxurious.
- Motion blur: `Render Properties > Motion Blur` ON for Cycles, shutter 0.5; for Eevee Next enable motion blur in render properties too.

## 3. Lighting (studio look, Cycles)

| Light | Type | Power/Size | Position |
| --- | --- | --- | --- |
| Key | Area (softbox), 40-60 cm | 200-400 W at 1 m | 45° right-front, 30-40° elevation |
| Fill | Area, 60-80 cm | 30-50% of key | 45° left-front, lower |
| Rim/Edge | Area strip 10x60 cm | 100-200 W | behind at 135°, slightly above |
| Top kicker | Area 30x30 cm | 50-100 W | directly above, slightly behind |
| Background | Large curved plane (cyclorama) with material dark matte `#0B0B0D` | lit separately by its own small light or emission | behind and under the product |

- Use a **seamless sweep** (plane curving up behind) for no horizon line: add a plane, enter edit mode, extrude the back edge and raise it with a bevel of 30-40 cm radius (Bezier curve extrude).
- Use large lights close to the product for soft, wrap-around reflections; add **black flags** (black planes) beside the product to create contrast gradients on metal.
- For glass: light with reflections (large bright panels) and let the background show through; a bright rim helps the edge read.

## 4. Materials (Principled BSDF)

| Material | Base Color | Metallic | Roughness | Extras |
| --- | --- | --- | --- | --- |
| Brushed metal | `#C8C8C8` | 1.0 | 0.25-0.35 (anisotropic 0.5) | Bump with Noise 0.02 strength |
| Polished gold | `#D4AF37` / linear | 1.0 | 0.05-0.12 | slight bump 0.005 |
| Glass | white | 0 | 0.0-0.03 | Transmission 1.0, IOR 1.45-1.52, Screen Space Refraction or full ray traced |
| Plastic (matte) | brand hex | 0 | 0.4-0.6 | Subsurface 0.05 for slight translucency |
| Frosted glass | white | 0 | 0.35 | Transmission 1.0, roughness 0.25 |

- Use **HDRI** (studio) for environment reflections in a `World` node (`Environment Texture`), strength 0.3-0.6; rotate it to place reflections nicely.
- For text/labels: create an image texture with the real label; use `Alpha` into Principled `Alpha` and blend mode `Alpha Hashed/Blended` (Cycles handles transparency naturally).

## 5. Render Settings

| Setting | Cycles | Eevee Next |
| --- | --- | --- |
| Samples | 128-256 + Noise Threshold 0.01 | 64-128 TAA |
| Denoise | OpenImageDenoise | - |
| Resolution | 2160x2160 (or 2160x3840 for 9:16) | same |
| Color management | AgX (Punchy/Medium High Contrast) or Filmic | AgX |
| Transparent film | On if compositing (EXR/PNG RGBA) | On |
| Device | GPU (OptiX/CUDA) | - |

- Render animation as **PNG frame sequence** first (resumable), then assemble: `ffmpeg -framerate 30 -i frame_%04d.png -c:v libx264 -crf 16 -pix_fmt yuv420p out.mp4`.
- For an alpha web use: `-pix_fmt yuva420p` WebM/VP9 or render EXR.

## 6. Compositing the Turntable

- Foreground: add a soft contact shadow (drop shadow in edit) if the ground doesn't already produce one; Cycles gives real contact shadow - keep it.
- Background: pure `#0B0B0D` or a vertical gradient `#101216 -> #050506` added in the edit; avoid a visible floor line.
- If you need a caption area, render with 15% margin at the bottom or side and place text there.
- Grain: 2-3% in the final edit to match other footage.

## 7. Anti-Patterns

- Wide-angle 20 mm camera (barrel distortion, cheap look).
- Hard point lights with no softbox (harsh specular hot spots).
- Roughness 0 on plastic (mirror-like, looks like CG).
- Glass rendered without transmission/IOR (looks like transparent plastic).
- Uneven rotation speed (Bezier interpolation on the 360 keyframes instead of Linear).
- Duplicate first/last frame (stutter at the loop point).
- Random HDRI that puts a busy room reflection in a polished bottle.
- Output 720p; product spins look soft.
- Enzyme/noisy renders (samples too low + denoise giving waxy surfaces).

## 8. QA Checklist

1. Loop frame 1 == frame 144's next (no duplicate, no jump).
2. Rotation interpolation Linear; 360° over 5-7s.
3. Camera 85-135 mm; product fills 70-80% of the frame height.
4. Lighting has key/fill/rim and soft reflections; no hot specular spots.
5. Materials: glass IOR 1.45-1.52 + transmission; metal roughness 0.05-0.35.
6. Render >= 2160 px; samples >= 128 + denoise (Cycles).
7. Color management AgX; background `#0B0B0D`, no horizon line.
8. Final MP4: H.264, CRF 16, yuv420p, 30 fps, loop verified.
