---
name: ae-monitor-screen-replacement
description: Replaces screens in footage with real UI or video using After Effects - corner-pin tracking, Mocha planar tracking, screen glow/reflection, motion blur matching and render ordering. Use for laptop/phone/TV shots in promos and demos.
---

# AE Monitor Screen Replacement

Replacing a screen = **track the plane precisely, match the light, and preserve reflections**. Bad screen replacements fail on three things: the corner drifts, the black level is wrong, or the glass reflections were wiped.

## 1. Choose the Tracking Method

| Shot | Best method | Notes |
| --- | --- | --- |
| Static camera, screen fills frame | Corner Pin by hand (4 points) | 5 minutes, perfect |
| Slow camera move | Mocha AE planar track (Perspective Corner Pin) | Most shots |
| Fast handheld | Mocha AE + adjust tracks per frame + motion blur | Tight |
| Screen partially occluded (hand) | RotoBrush mask on the occluder + Mocha for plane | 2-pass |
| Curved screen | Mesh/Bezier warp from the plane track + minor warp | Use Mocha MeshWarp or CC Lens |

## 2. Mocha AE Workflow

1. Apply Mocha AE to the footage, draw a **spline just inside the screen bezel** (bevel is not part of the plane; stay on the glass edge).
2. Check `Perspective` checkbox; track with `Translation, Scale, Rotation, Shear` off (they are for 2D); use `Perspective` + `Scale` only if needed.
3. If the track fails, add search area, or track a static feature; minimize `Min % Pixels Used` to ~20-30% for smooth surfaces.
4. Export `Track Data` -> `Corner Pin (AE)`. Apply the corner pin to the replacement layer with the same comp size.
5. Verify at 100%: corners align with the screen's inner bezel at the first, middle and last frames.

## 3. Lights and Reflections (the "glass" finish)

- The replacement must be **slightly darker** than the original UI brightness on the actual footage - multiplied with the screen's ambient light. Use `Multiply` or `Screen` blend modes:
  - **Ambient glow**: `Screen` a blurred copy of the original screen layer over the replacement at 30-50%? No - the original screen has the wrong content. Instead, extract the **glass reflections** with a soft `Screen` layer: duplicate the original footage, mask the screen area, blur it heavily (60-100 px), `Screen` at 15-30%.
  - **Darks**: make the replacement's black at 4-8 IRE (not 0) via `Levels` so it matches the phone's black.
- Add a subtle **edge vignette** inside the screen (radial gradient dark 20%) to sell the panel's recess.
- Motion blur: enable `Motion Blur` on the replacement layer with shutter 180°; match the footage's blur (fast pans look smeared on the replacement if no motion blur).
- Noise/grain: add 2-4% grain matching the plate (use `Add Grain` with the same size as the footage).
- Anti-aliasing: feather the corner-pin edges by 0.5-1 px to avoid jaggies at the bezel.

## 4. Screen Content Preparation

- Match resolution to the screen's on-screen pixel size (e.g. a 13" laptop at 40% of a 1080p frame needs ~600 px wide content, not 4K - avoid downscale moiré: use `Bicubic Sharper` or a 2x canvas and let AE downscale).
- Set the UI to the **device's aspect ratio** (16:10 MacBook, 19.5:9 iPhone) so text isn't stretched.
- For scrolling pages: animate a long comp inside the corner-pinned layer; keep scroll speed natural (300-600 px/s at phone size).
- Hide the OS cursor in the recording; add a custom cursor on top of the screen layer (inside the pin chain) if needed.
- Match the screen's refresh/motion blur to the plate: slow the UI to 80-90% if the footage is 30 fps and the screen recording is 60 fps.

## 5. Layering Order (critical)

```
[original footage]
  ├─ [glare/reflection copy]   Screen/Add, blurred, 15-30%
  ├─ [replacement screen]      corner-pinned, with its own glow
  ├─ [bezel/shadow edge]       multiply, inside edge
  └─ [occluder roto]           hand/finger in front (masked from original)
```

- Always put the **occluder roto** (hand passing in front) above the replacement, masked from the original footage; if there's no clean plate, use RotoBrush.
- A quick "screen on" light: add a `Glow` (threshold 70%, radius 20-40 px, intensity 0.3-0.6) around bright UI areas.

## 6. Timing Details

- Screen off -> on: black for 2-4 frames, a 2-frame white flash, then content fades in 4-6 frames (like a real display wake).
- UI transitions inside the replacement: use the app's own animations (Remotion/HTML captures) rather than hard switches.
- If you're tracking a phone held in hand, add a tiny 1-2 px drift on the corner pin; a perfectly static screen in a shaking hand reads as fake.

## 7. Anti-Patterns

- Tracking the bezel instead of the screen glass (perspective off by a few px).
- No reflections (looks pasted, flat).
- Replacement brighter than the environment lighting.
- Stretching 16:9 UI into a 19.5:9 phone (distortion).
- Missing motion blur on a moving shot.
- Jagged corner edges (no 0.5-1 px feather).
- The phone is turned off in the plate but the reflection of a bright room appears on the "on" screen (inconsistent).
- Ignoring occlusion (hand disappears behind the screen).
- Text in the screen UI unreadable at final size (keep UI text >= 18 px effective).

## 8. QA Checklist

1. Corner alignment at first, middle, last frame within 1-2 px of the inner bezel.
2. Blend modes applied: reflection copy (Screen 15-30%), darks at 4-8 IRE.
3. Motion blur enabled and matched to plate shutter.
4. Grain matches the plate (size and strength).
5. Occluders above the replacement.
6. UI aspect ratio matches the device; text readable at final size.
7. Screen "power on" flash/fade if the plate shows a power state change.
8. Rendered stills compared side-by-side with the plate at 100% zoom, 3 frames.
