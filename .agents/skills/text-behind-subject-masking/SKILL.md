---
name: text-behind-subject-masking
description: Places large typography behind a person or object using rotoscoping, auto-masking, depth-based masking or a quick garbage matte - exact After Effects/Premiere/DaVinci steps, FFmpeg luma-matte alternative, and typography sizing that reads on mobile. Use for cinematic title cards and punchy reel headlines.
---

# Text-Behind-Subject Masking

Big type behind a person = instant cinematic depth. Three ways to get it: a roto matte, a depth matte, or a clean-plate luma matte. Pick by how long the subject stays in place.

## 1. Method Selector

| Situation | Method | Time cost | Quality |
| --- | --- | --- | --- |
| Subject holds still 1-3s | Auto-roto + refine hair edges | 5-15 min | Excellent |
| Subject moves, short clip | Rotobrush / Object Mask (AE), Magic Mask (DaVinci) | 15-40 min | Good-Excellent |
| Static camera, static background | Duplicate layer + luma matte (text only behind subject) | 5 min | Perfect |
| Fast motion, 5s+ | Depth matte (Depth Scanner/AI depth) + mask refine | 20-40 min | Good |
| No roto available (FFmpeg) | Keyed matte by color/contrast + `alphamerge` | 10 min | Medium |

## 2. After Effects Steps (Roto)

1. New comp, import shot, duplicate subject layer (place the top copy above the text layer).
2. On the top copy: `Roto Brush` (or `Object Mask` in newer AE) -> drag over the subject; refine the **strand** edges on hair with the Refine Edge brush.
3. Freeze the Roto Brush (propagation paused) and step through every 5th frame fixing holes; enable "Reduce Chatter".
4. Put the text layer *between* the bottom footage and the top roto'd copy.
5. Add a subtle 6-10 px drop shadow on the text (opacity 40%) so it separates from the background.
6. Feather the mask edge 0.5-1 px; never leave it hard unless the source is razor sharp.

## 3. Static-Camera Luma-Matte Trick (fastest and cleanest)

If the camera is locked off:
1. Take a clean plate of the empty background (shoot 2s before the subject enters).
2. Duplicate footage; the top layer: cut out the subject region with a rough mask, feather 2-4 px.
3. The text sits below that top cut-out layer - or use the clean plate as the background layer behind the text for only the masked region.
4. Result: no roto required; the text slides behind the person's cared-about edge.

## 4. DaVinci Resolve (Magic Mask)

1. Color page -> Magic Mask -> Person mode -> draw the stroke on the subject.
2. Track forward (`Track -> Forward`) with `Better` quality for hair; refine with the `Refine` brush on edges.
3. Add the text in Fusion (Text+); connect the mask as an `Alpha` / `Polygon Mask` between background and text: `Merge` text behind `Key` output.
4. For a quick version, use the 3D Keyer on a green backdrop (see `green-screen-commentary-edit`).

## 5. FFmpeg Matte Option (for a static subject on high-contrast background)

```bash
ffmpeg -i bg.mp4 -i subject_green.mp4 -filter_complex \
"[1:v]chromakey=0x00B140:0.3:0.1,alphaextract[matte];\
 [1:v]chromakey=0x00B140:0.3:0.1[fg];\
 color=black:s=1080x1920,drawtext=text='YOUR TITLE':fontsize=210:fontcolor=white:x=(w-text_w)/2:y=420[txt];\
 [txt][matte]alphamerge[txtm];\
 [0:v][txtm]overlay=0:0[t1];\
 [t1][fg]overlay=0:0" -c:a aac out.mp4
```
This draws the text, masks it by the subject's matte (so the text disappears *inside* the subject shape), then puts the subject back on top. Works without a roto for a green-screen subject.

## 6. Typography Spec for "Behind" Titles

| Property | Value |
| --- | --- |
| Font size | 140-260 px on a 1080-wide canvas (text should span 70-95% of the width) |
| Weight | Black / ExtraBold, tight tracking (-2 to -4) |
| Color | Cream `#F4EBDD` or white `#FFFFFF`; accent `#E5B94C` for one word |
| Line height | 0.9-1.0 |
| Position | Center or slightly above center (y 40-52%) so the subject's head sits in front of the letters |
| Motion | Slow rise 20-40 px over 0.4-0.6s with ease-out, or scale 1.03 -> 1.0; no bouncing |

Text behind a subject reads twice: the subject silhouette gives the depth and the type becomes a frame for them.

## 7. Anti-Patterns

- Mask flicker on hair/wispy edges (refine or simplify to a tighter silhouette).
- Text color too close to the background (no separation) - check grayscale contrast.
- Title smaller than 100 px (unreadable on mobile).
- Roto on fast-motion for 10s with no hole-fix pass (holes around fingers/arms).
- Text covering the subject's face.
- Layering text in front of the wrong part (e.g., text should be behind the arm but is in front).
- A 3D bevel/extrude on the type - breaks the flat cinematic look.

## 8. QA Checklist

1. Mask edge clean on every 5th frame at 100% zoom.
2. Text contrast >= 4.5:1 against the background region it sits over.
3. Font size >= 140 px; no word clipped by frame edge.
4. Text motion is one smooth ease, no bounce.
5. Face never covered.
6. Drop shadow/low contrast fix present where the text meets bright background.
7. Export check at phone size: the word is readable in 0.3s.
