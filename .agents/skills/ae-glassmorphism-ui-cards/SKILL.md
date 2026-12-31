---
name: ae-glassmorphism-ui-cards
description: Builds frosted-glass UI cards and panels in After Effects - backdrop blur, layered stroke/fill, inner highlight, noise, specular sweep and floating 3D tilt. Includes exact layer stack, effect values and CSS-equivalent specs for matching web and video.
---

# AE Glassmorphism UI Cards

Frosted glass = **blurred background + translucent white fill + thin border + a top-edge highlight + noise**. On video it must also react to light (a slow specular sweep) and move with parallax so it reads as a physical pane.

## 1. Layer Stack (bottom to top)

| # | Layer | Settings |
| --- | --- | --- |
| 1 | Background (image/gradient) | Slightly saturated; the blur will desaturate it |
| 2 | Backdrop sample (duplicate of 1) | `Gaussian Blur` 40-80 px; masked to the card shape (+2 px) |
| 3 | Card fill | White `#FFFFFF`, opacity **10-18%** (dark theme) or `#FFFFFF` 55-65% (light theme) |
| 4 | Border | Stroke `#FFFFFF` 1.5-2 px at **25-35%**; or 1 px inner + dark 1 px outer for depth |
| 5 | Top-edge highlight | A 1-2 px white line at 60-80% opacity fading to 0 at 40% width, or a gradient stroke |
| 6 | Inner shadow | `Drop Shadow` black 30-45% opacity, 0 px distance, 30-60 px size (creates depth inside) |
| 7 | Outer shadow | `Drop Shadow` black 25-50%, y 30-60 px, blur 60-120 px |
| 8 | Noise | `Noise` 2-4% (or a 200x200 grain PNG overlay, Soft Light 8-12%) |
| 9 | Content (text/icon) | Never blurred; `#F4EBDD` / `#FFFFFF` at 92-100% |

## 2. Building It Without Extra Plugins

1. Draw the card shape (Rounded Rectangle, radius 24-32 px).
2. Duplicate the background layer above the card, place a slightly feathered copy of the card mask (+2 px) on it, apply `Gaussian Blur` (repeat edge pixels ON; don't let edge pixels bleed transparent).
3. **Do not use "Lens Blur"** for cards - it has depth artifacts at the edges; Gaussian or Camera Lens Blur (with radius 0 for edges) is fine.
4. Add a **Fractal Noise** layer inside the card clipped to the shape, low contrast (5-10%), opacity 4-8%, animated `Evolution` at 0.1-0.2 rev/s for living texture (optional).
5. Add a **specular sweep**: a soft white gradient bar (linear gradient white 40% -> 0) clipped to the card, rotated 20°, animated across x from -150% to 150% over 0.8-1.2s, blend mode `Add` or `Screen` at 25-40% opacity. One sweep per 3-4s max.

## 3. CSS Equivalent (for matching web UI)

```css
.glass {
  background: rgba(255,255,255,.10);
  border: 1px solid rgba(255,255,255,.28);
  border-radius: 28px;
  backdrop-filter: blur(48px) saturate(140%);
  -webkit-backdrop-filter: blur(48px) saturate(140%);
  box-shadow: 0 32px 80px rgba(0,0,0,.45), inset 0 1px 0 rgba(255,255,255,.35);
  position: relative; overflow: hidden;
}
.glass::after {           /* noise */
  content: ""; position: absolute; inset: 0; opacity: .06; pointer-events: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.8'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
}
```

Match AE `Gaussian Blur` to CSS `backdrop-filter`: CSS 48 px blur ≈ AE Gaussian Blur 48 px on a 1920-wide comp (scale proportionally at other heights).

## 4. Motion (make it feel physical)

- Entrance: y +40 px, scale 0.96 -> 1.0, opacity 0 -> 100 over 10-14 frames, ease-out cubic (or 85% influence).
- Floating: parent to a null with a gentle wiggle (freq 0.25-0.4, amp 4-8 px), plus a rotation ±0.6°.
- Parallax: cards at different z (Z = -300 to +200) with the camera; move camera 20-60 px total so cards shift 4-12 px relative to each other.
- 3D tilt: enable 3D, `rotateY` 6-10°, `rotateX` 3-5°; add a small `Advanced 3D > Geometry Options` bevel only if needed (bevel 1-2 px, don't overdo).
- Cursor/click (if demo): highlight ring 1-2 px `#E5B94C` at 60% + a 0.96 press scale for 2 frames.

## 5. Colors and Accessibility

| Theme | Fill | Border | Text | Notes |
| --- | --- | --- | --- | --- |
| Dark luxury | #FFFFFF 10-14% | #FFFFFF 22-30% | #F4EBDD | Background #0B0B0D with color glow |
| Light editorial | #FFFFFF 55-65% | #FFFFFF 80% | #111418 | Background pale photo |
| Brand accent | `#brand` 12-18% | `#brand` 40% | #FFFFFF | Keep saturation of base image |

- Ensure text contrast >= 4.5:1 **after** the blur; sample the final composite in Photoshop/Eyedropper.
- Don't stack glass on glass more than 2 layers (muddy, low contrast).

## 6. Anti-Patterns

- Blur that leaks outside the card edge (feather 0).
- Border 0 px (flat panel, loses the glass edge).
- Fill 30%+ (looks like a gray box, hides the background).
- Blurring the content inside the card.
- Noise at 15%+ (looks like a dirty screen).
- Heavy drop shadow + glow + 3D bevel on the same card.
- Specular sweep every second (distracting, cheap).
- Using `Lens Blur` on a card near the edge of the frame.

## 7. QA Checklist

1. Blur clipped exactly to the card shape (+1-2 px), no edge halo.
2. Fill 10-18% dark / 55-65% light; border visible at 100% zoom.
3. Top highlight and outer shadow both present for depth.
4. Text contrast >= 4.5:1 on the final composite.
5. Noise <= 4%.
6. Entrance 10-14 frames, ease-out; parallax subtle.
7. Specular sweep <= 1 per 3-4s, opacity <= 40%.
8. Matches the CSS spec if this is a web-matched promo (same radius, blur, opacity).
