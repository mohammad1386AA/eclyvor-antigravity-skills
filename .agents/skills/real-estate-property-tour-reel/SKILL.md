---
name: real-estate-property-tour-reel
description: Edits property tour reels and listing videos - walk-through shot order, gimbal/turn transitions, room title cards, stat overlays, bright clean HDR-ish grade and a closing CTA for agents. Use for real estate agents, Airbnb hosts and property content creators.
---

# Real Estate Property Tour Reel

Real estate reels sell a **feeling of the space in 30-45s**. The viewer needs: where it is, the best room first, the numbers (beds/baths/price/sqm), and a clear agent CTA. Bright, clean, wide, stable, fast.

## 1. Shot Order (25-45s, 6-9 shots)

| Shot | Length | Content |
| --- | --- | --- |
| Exterior / curb appeal | 2-3s | Front elevation with a slow push-in, text "3BR / 2BA / 140m²" |
| Entrance / hallway | 1.5-2s | Step-through, gimbal forward |
| Living room (best shot) | 3-5s | Wide, straight lines, reveal the whole space |
| Kitchen | 2-3s | Pull-back from counter, then quick detail of the island |
| Main bedroom | 2-3s | Doorway reveal, light window shot |
| Bathroom | 1.5-2s | Slow pan, white balance neutral |
| Best feature | 2-4s | Balcony view, pool, garden, garage |
| CTA card | 1.5-3s | Price, agent name, handle/phone, "DM for viewing" |

Hook rule: start on the **most photogenic room or the view**, not the front door - then the exterior second.

## 2. Camera & Transition Rules

- Shoot vertical **4K 30/60 fps** at 24 mm-equivalent or wider; keep the horizon level in every shot (gimbal).
- Walk speed 0.6-0.8 m/s; never faster.
- Transition between rooms with a **forward-push mask** (doorway wipe): mask opens along the door frame; or hard cut on the turn.
- No whip pans (they're for hype edits); use straight cuts on motion (mid-stride, mid-pan) or a 4-frame linear slide.
- Add a 0.5s grace trim before/after each clip to kill gimbal settle.

## 3. Grade and Exposure

- Clean, bright, neutral: expose interiors to +0.3 to +0.7 EV, lift shadows (don't crush).
- White balance: warm 3800-4600K feel, correct any green cast from fluorescent bulbs (use tint controls).
- Saturation 1.0-1.1; avoid HDR overprocessing ("real estate HDR" halos around windows).
- Windows should not be blown out if avoidable: use a masked exposure layer to pull -0.7 EV on the window area.
- Optional: sky replacement only if overcast and consistent across shots.
- Grain 0-2% only; sharpness 0.5; no vignette.

Geometry fixes (important for property):
- Vertical/vertical lines: apply lens correction / "vertical transform" in Premiere/DaVinci so wall edges are straight (not leaning).
- Declutter: blur or clone-stamp personal items, cables, bins when they draw the eye.

## 4. Overlay System

| Element | Spec | Timing |
| --- | --- | --- |
| Property headline | 56-72 px bold, top y = 12-18% | 0-3s |
| Stat strip | 3-4 chips (beds, baths, sqm, price) 32-40 px | 0-4s then hide |
| Room label | 36-44 px, bottom-left | first 1s of each room |
| Feature callout | Arrow + 2-3 words (e.g. "South-facing") | on the feature shot |
| Agent CTA | Name + handle + "DM for viewing" | last 2-4s |

Font: Inter/Manrope/Vazirmatn; brand accent color for chips (e.g. deep green `#1F5C4A` or gold `#C8A24A`).

## 5. Audio

- Soft, warm background music (no aggressive drums); piano/lo-fi/ambient at -24 to -22 LUFS.
- Optional voiceover walkthrough (agent speaks 20-30s): -16 LUFS, de-essed, small room reverb removed.
- Add tiny foley only if there is a door opening/close.
- Kill wind noise from exterior shots; normalize dialogue to -16 LUFS; master -14 LUFS / -1 dBTP.

## 6. Hook and Copy Templates

- "This 3-bed in [area] just hit the market - and look at that kitchen."
- "POV: you're touring a $480k home with the best view in [city]."
- "Before you buy in [area], look at the light in this living room."
- Persian: "این خونه ۱۴۰ متری توی [محله] همین الان لیست شده" / "قبل از خرید توی [محله] این نورِ پذیرایی رو ببین".

Price/CTA must be accurate and compliant with local advertising rules (written permission for the listing, no misleading stats).

## 7. Anti-Patterns

- Starting with a 5s agent selfie intro (viewers leave before seeing the house).
- Fisheye/ultra-wide distortion turning door frames into curves.
- Over-exposed windows (white blobs) or dark rooms (espresso brown).
- Shaky handheld walking without stabilization.
- 60s single continuous walkthrough with no cuts.
- Missing price/size/beds - the three questions every viewer asks.
- Loud music over a voiceover.
- Text on top of the window or the property's best feature.

## 8. QA Checklist

1. Hook shot is the best room/view; respect the 0-3s.
2. Every shot is level (horizon and verticals).
3. Windows not clipped; interiors bright; white balance neutral.
4. Stat strip shows beds/baths/sqm/price accurately.
5. Room labels appear for <= 1s each, not covering the room's key feature.
6. CTA card holds 2-4s with contact details readable.
7. Audio -14 LUFS / -1 dBTP; no wind noise.
8. Total runtime 25-45s; loop clean if used as a Reel.
