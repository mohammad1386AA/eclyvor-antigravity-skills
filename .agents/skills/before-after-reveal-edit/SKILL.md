---
name: before-after-reveal-edit
description: Builds high-tension before/after and transformation reveal edits - wipe, slide, split, snap-zoom reveals, matching shots and grade for the "after", pacing to the payoff and loop. Use for renovation, fitness, design, retouch, makeup, coding and product-transformation reels.
---

# Before / After Reveal Edit

The entire genre is **withholding + contrast**. Protect the contrast: the "before" must be shown plainly, the "after" must hit in its final, graded, sharpened form on the beat, and the two frames must be matched in framing so the viewer's eye locks on the same anchor point.

## 1. Reveal Types

| Reveal | Mechanics | Best for |
| --- | --- | --- |
| Hard cut on beat | Cut before -> after on the snare/drop | Fitness, makeup, design |
| Wipe mask | Mask moves L->R in 8-14 frames | Renovation, retouch, closets |
| Snap zoom | Zoom-in 1.0 -> 1.25 with 2-frame white flash on the "after" | Product, car detail |
| Split hold | 50/50 split shown, then collapse to "after" full frame | Real estate, photo edit |
| Timelapse -> cut | Fast-forward progress then still reveal | Build/renovation |
| Mirror slide | Vertical divider draggable/animating across the same photo | Photo retouch, retouch demos |

## 2. The Rules of Contrast

- "Before": flat/neutral grade (no LUT), natural sound, slight wide; do NOT make "before" artificially ugly with gray/washed grade - viewers punish fake contrast.
- "After": protected highlights, +10-15 contrast, +5-10 clarity, sharpness 0.6-1.0, grain 4-6%, full audio mix.
- Match the **camera height, lens, and position** to the centimeter (tripod mark). If framing differs, align in post with corner-pin or a 1-3% scale + crop.
- Give the "after" **longer screen time** than the "before" (ratio 1:1.5 or 1:2).
- Hold the "after" for at least 2.5-4s so the viewer can study it; then loop back to "before".

## 3. Timing Template (20s)

| Time | Content | Audio |
| --- | --- | --- |
| 0-1.5s | "Before" + text "Wait for it" / "POV: 3 hours of work" | Raw ambient, low music |
| 1.5-6s | Before walkthrough / progress timelapse | Tick/timelapse, music building |
| 6-8s | Riser builds into the reveal | Riser 1.5-2s, then silence 0.2-0.3s |
| 8-9s | Reveal (wipe/snap) | Impact + music drop |
| 9-16s | After at multiple angles (2-3 shots, 1.5-2.5s each) | Full music bed |
| 16-20s | After hold + text takeaway, loop to before | Music rings out |

## 4. Mask Wipe with FFmpeg

Animate a horizontal wipe from x=0 to x=width over 12 frames using a `geq`-free approach with `crop` + `overlay` x expression:

```bash
ffmpeg -i after.mp4 -i before.mp4 -filter_complex \
"[1:v][0:v]blend=all_expr='if(lt(X,W*t/0.4),A,B)'" -c:a copy wipe.mp4
```
(0.4s wipe; use `t/0.27` for a 8-frame wipe at 30 fps.)

In NLEs: a linear wipe from a scene-transition preset with ease-out (70% of the movement in the first half), 10-14 frames at 30 fps. Never a default 1s cross-dissolve for a reveal.

## 5. Split-Screen Compare

- Vertical split: divider at 50% -> animate to 0% (after wins) in 12-18 frames.
- Add labels "BEFORE" / "AFTER" in 28-36 px, small, top corners - never giant.
- For tall objects, horizontal split at 55% (subject's eye line).

## 6. Typography and Copy

- Before label: "BEFORE" muted `#8E8E93` 32 px; After: "AFTER" accent `#E5B94C` 32 px or a check mark.
- Overlay stat if relevant: "3 hrs", "in 4 weeks", "18 layers -> 3" - concrete numbers beat adjectives.
- Keep all text in top 15% or bottom 60-70% (clear of UI).

## 7. Anti-Patterns

- Moving the camera between before/after (breaks the match; viewer feels tricked).
- Applying a LUT only to "after" so colors clash.
- Reveal in the first 3 seconds - no tension.
- Reveal with 4 shots of "after" all looking the same.
- Loud horn/air-horn impact on the reveal - sounds like a 2015 compilation.
- Text covering the reveal moment.

## 8. QA Checklist

1. Before and after share the same anchor point (corner, door frame, face position) within 2% of frame.
2. Before is neutral, after is graded/sharp (no fake ugliness on before).
3. Reveal lands on the musical accent; 0.2s silence pre-hit.
4. After screen time >= 1.5x before screen time.
5. After holds >= 2.5s.
6. Labels small and outside the subject's area.
7. Final frame loops cleanly to the first "before" frame.
8. -14 LUFS integrated, -1 dBTP true peak.
