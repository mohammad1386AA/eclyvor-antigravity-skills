---
name: faceless-documentary-shorts
description: Produces faceless documentary/explainer shorts - archival and stock sourcing, AI voice vs text-only narration, chapter pacing, map and text-assisted storytelling, citation overlays and content-safety. Use for history, science, finance and "how X works" channels without a host.
---

# Faceless Documentary Shorts

No face, no talking head: the story is carried by **stock/archival footage, kinetic text, maps, and a tight narration**. The craft is to keep visual information flowing while the narration carries the argument.

## 1. Structure (55s template)

| Beat | Time | Visual | Narration |
| --- | --- | --- | --- |
| Cold open | 0-4s | The most striking image/archival clip + bold claim text | Hook claim (<= 12 words) |
| Context | 4-14s | 2-3 archive clips, date/graph overlay | Who/when/where, one number |
| Complication | 14-32s | Map, chart, diagram, B-roll | The turn/tension, slower pace |
| Resolution | 32-46s | Archival payoff, before/after | The answer, concrete number |
| Takeaway | 46-55s | Text card + source overlay | 1-line lesson + loop line |

## 2. Sourcing Rules (legal + safe)

- Use **public-domain** material: US government works (NASA, Library of Congress, NARA), Wikimedia Commons (check each file's license), Pexels/Pixabay/Mixkit (license per item).
- **Check the license per item**, not per site; log source URL, author, license in `sources.md`.
- Prefer footage > 70 years old (public domain in most jurisdictions) and avoid identifiable living people in misleading contexts.
- Never use copyrighted movie/TV clips, music videos or premium stock watermarks. No Netflix/YouTube rips.
- Music: CC0/royalty-free or platform library; keep a receipt.

## 3. Narration Options

| Option | Pros | Cons | Use |
| --- | --- | --- | --- |
| Human VO | Trust, nuance | Cost, time | If budget allows |
| AI TTS | Fast, cheap | Flat; mispronounced names | Mid-tier explainers; always proof-listen |
| Text-only (captions carry it) | No voice rights issues | Lower completion for story | Aesthetic/ASMR/doc style |

TTS direction: choose a voice with restrained pacing, lower speed to 0.92-0.96x, add 150-250 ms pauses at sentence ends, and re-generate sentences with wrong emphasis. Never leave an AI voice reading a number wrong ("1804" as "one eight zero four"). Normalize voice to -16 LUFS.

## 4. Visual Information Density

- Change something every **2.0-3.0s**: cut clip, move map, reveal text highlight, zoom on archive photo.
- **Ken Burns**: 1.00 -> 1.08 over 4-6s on still photos, alternating directions (never the same direction twice).
- **Archive treatment**: slight sepia/desat (`saturation 0.85`, warm `#3B2A1E` tint at 8%), film grain 6-8%, 2-3 px gate weave? Simpler: subtle 1.5% scale drift + 0.5 px jitter is optional; keep it clean.
- **Text overlays** carry stats: big number 160-220 px, label 40-52 px; appear on the spoken number with a 4-frame pop.

## 5. Map and Diagram Beats

- Show a simple flat map (no 3D globe spin for every mention) with the route/area drawn on in 0.6-1.2s (`stroke-dashoffset` style animation).
- Highlight the country/region in `#E5B94C` over desaturated gray `#3A3A3C`.
- One map per geography change, hold 2.5-4s, zoom in 1.0 -> 1.15 toward the subject.
- Charts: annotate the one number that matters; no full dashboards.

## 6. Font and Text System

- Headlines: a high-contrast serif (Playfair Display / Cormorant) for "documentary" feel, or a grotesque (Inter/Helvetica Now) for modern explainer.
- Data/number: tabular monospace (JetBrains Mono/IBM Plex Mono).
- Persian: Vazirmatn for body + a Nastaliq/serif accent for quotes; keep Latin names on separate lines.
- Bottom caption band at `y = 66%-74%` (short version: 3-5 words per chunk); source tag at y = 80%, 26-30 px, 65% opacity.

## 7. Sound Design (no voice version especially)

- Ambient bed per era/location (wind, city, machinery) at -30 LUFS.
- Transition whooshes soft; hits on key numbers.
- Text typing/click only if the aesthetic calls for it.
- Music arc: sparse at context, fuller at complication, drop at the resolution, fade to loop.
- Master -14 LUFS integrated, -1 dBTP true peak.

## 8. Credits and Trust

- Source line at the bottom of the relevant clip: "Source: NASA / Wikimedia (CC BY-SA 4.0)" — 24-28 px, 0.5 opacity.
- End card: 2-3 main sources listed for 2-3s + "Sources in description".
- Don't claim facts without a source; put uncertain claims as "reportedly".

## 9. Anti-Patterns

- Drone stock footage of unrelated cities (generic filler reads as low effort).
- AI voice reading 3 minutes of monotone with zero pauses.
- All photos with the same slow zoom-in and no cut for 8s.
- Fake archival filter (heavy sepia + scratches) on modern footage.
- Copyrighted clips or watermarked stock.
- Text walls (6+ lines at once).
- No source citation for contested claims.

## 10. QA Checklist

1. Hook claim in first 4s, stated in <= 12 words.
2. Visual change every <= 3s.
3. Every stock/archive item has a license logged in `sources.md`.
4. TTS names/numbers proof-listened; speed 0.92-0.96x.
5. Map/chart beat present where geography/data matters.
6. Captions inside safe zone, 3-5 words per chunk.
7. Sources shown on screen + listed in description.
8. -14 LUFS, -1 dBTP, safe-area check, loop line at the end.
