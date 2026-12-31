---
name: tech-saas-product-launch-video
description: Produces SaaS and tech product launch videos (logo reveal, UI zooms, feature callouts, pricing/CTA card) with a clean modern motion look, screen-recording polish, kinetic type and calibrated sound design. Use for product launches, feature announcements and landing-page hero videos.
---

# Tech / SaaS Product Launch Video

Launch videos sell **clarity + momentum**: what it is in the first 3s, 3 features max, a polished UI that feels alive, and one CTA. 30-60s horizontal (16:9) for a landing page hero, 20-35s vertical cutdown for socials.

## 1. Structure (45s, 16:9)

| Beat | Time | Content |
| --- | --- | --- |
| Logo + tagline | 0-3s | Logo reveal, one-line positioning "The dashboard for X" |
| Problem | 3-9s | 2-3 pain-point stat cards (type-only), fast |
| Product reveal | 9-16s | UI floating in 3D space, cursor demo begins |
| Feature 1 | 16-24s | Screen zoom + callout label + 1 number |
| Feature 2 | 24-32s | Different UI area, maybe a mode switch animation |
| Feature 3 | 32-40s | The "wow" feature (AI action, integration flow) |
| CTA | 40-45s | Logo + url + "Start free" card, hold >= 3s |

## 2. Screen Recording Polish (do this before editing)

- Record at **2560x1440 or 2880x1800 @ 60 fps**, browser zoom 110-125%, hidden bookmarks bar, clean profile, no notifications.
- Cursor: hide the OS cursor and add a large custom cursor in post (24-32 px, dark with a 2 px white outline, 0.2s ease on click).
- Slow the recording to 50-70% for zooms; add 0.15s ease-in/out on every pan.
- Fake data: realistic names and avatars (no test/example strings), consistent brand colors, no empty states, no debug bars.
- UI zoom: 1.0 -> 1.6-2.2 over 0.6-0.9s on the feature area, with a `drop-shadow(0 40px 80px rgba(0,0,0,.45))` and a 2-3° tilt or a gentle 3D rotateY(8deg) for depth.

## 3. Feature Callout System

- Label: 28-36 px medium, 1-3 words, connected by a 1-2 px line to the UI element; highlight the element with a 2-3 px accent ring or a highlight box at 15% accent.
- Appears with a 4-frame pop and holds 2.5-4s.
- Step counter top-left "01 / 03".
- Max 3 callouts per feature; never annotate every button.

## 4. Visual System

| Element | Value |
| --- | --- |
| Background | Deep neutral `#0B0D12` gradient to `#11151D`, or light `#F5F6F8` for docs-style |
| Accent | One brand color (e.g. `#5B8CFF` or `#22D3A6`) |
| Type | Inter / Geist / Manrope; headings 72-120 px, tracking -2% |
| Cards | 20-28 px radius, 1 px border at 8% white, blur backdrop 20 px |
| Motion | Ease-out cubic (`cubic-bezier(.16,1,.3,1)`) 300-500 ms; springs for pops |
| Grain | 2-3% subtle noise over the gradient to kill banding |

- Every element animates in from a consistent direction (up + 16-24 px + fade) with 40-80 ms stagger.
- Zoom transitions: 1.0 -> 1.15 over 12 frames + 3-frame crossfade or a 6-frame directional blur.

## 5. Kinetic Type

- Headline reveal: per-word mask reveal (clip-path bottom-up) 40 ms stagger, 400 ms each, ease-out.
- Numbers: count-up 0 -> value over 0.6-1.0s; tabular figures.
- Use a single type scale (e.g. 96/64/40/28/20) - never invent sizes mid-video.

## 6. Sound Design

- Music: modern synth/ambient-electronic, no heavy vocals; 95-110 BPM, tempo picked so cuts land on bars.
- UI SFX: soft "tick" 100-200 ms on clicks, airy whoosh on transitions, sub "thump" (60-80 Hz) on logo reveal and feature reveals.
- Keep UI SFX peaks at -12 to -8 dBFS; music -22 to -20 LUFS under VO.
- Voiceover: 150-170 words per minute, -16 LUFS; or no VO (kinetic type only) with louder music.
- Master: -14 LUFS integrated, -1 dBTP.

## 7. Vertical Cutdown (1080x1920)

- Reframe: screen content cropped to 9:16 loses sides - record a **second 9:16 capture** or design layouts that live in the center 1080-wide column.
- One feature per 6-8s; hook line in first 2.5s ("Your team's X in one screen").
- Captions burned in 3-5 words/chunk at y = 64%-72%.

## 8. Anti-Patterns

- Recording at low resolution (blurry UI = amateur).
- Cursor jumping unnaturally (teleporting between clicks).
- 10 features in 30s (nothing is remembered).
- Showing obvious dummy data ("test user", example-style addresses, filler paragraphs) on screen.
- Music louder than the VO.
- UI at 3D tilts that distort so much text becomes unreadable.
- Selling with vague superlatives ("revolutionary", "game-changing") instead of a number or outcome.
- No visible CTA or a CTA < 2s.

## 9. QA Checklist

1. One-line positioning visible by 3s.
2. <= 3 features, each with one callout and one concrete number/outcome.
3. UI recorded >= 1440p/60; text readable after zoom at 1080p output.
4. Fake data is realistic and brand-consistent.
5. Easing consistent (ease-out cubic/spring) across elements.
6. Audio: music/SFX balanced, VO -16 LUFS, master -14 LUFS / -1 dBTP.
7. CTA holds >= 3s with URL spelled correctly.
8. Vertical cutdown exists for socials; captions in safe zone.
