---
name: listicle-reel-architecture
description: Structures "3/5/7 things" listicle reels with escalating item weight, on-screen numbering, progress bars, per-item micro-structure and a strong final item. Use when scripting or editing roundup, tips, tools, mistakes or ranking short videos.
---

# Listicle Reel Architecture

Listicle reels fail when all items have equal weight - the viewer learns the pattern by item 2 and leaves. Build a **weighted ladder**: item 1 short and easy, middle items tighter, last item the biggest.

## 1. Number and Length Budget

| Items | Total runtime | Per item | Hook | Outro |
| --- | --- | --- | --- | --- |
| 3 | 30-40s | 9-12s | 2s | 1.5-2s |
| 5 | 45-60s | 7-10s | 2s | 2s |
| 7 | 55-75s | 6-8s | 2s | 2s |
| 10 | 75-95s | 6-7s | 2s | 2s |

Never exceed ~1:30 at 10 items; split into parts.

## 2. The Weighted Ladder

- Item order: **strong #2 first** (not the best), save the best for last. "Third one changed my workflow" style callout in the hook.
- Item 1: 70% of average duration (quick win, builds trust).
- Items 2..n-1: 100-110% of average.
- Item n (last): 130-150% of average - the payoff.
- Hook line must tease a specific item: "wait for #4" beats "here are 5 tips".

## 3. Per-Item Micro-Structure (4 beats)

| Beat | Time per item | Visual | Caption |
| --- | --- | --- | --- |
| Number slam | 0.3-0.5s | 2-3 frame scale pop, accent color | "3" big, 120-160 px |
| Name/label | 1-1.5s | Card title or product close-up | 2-4 words |
| Proof | 60% of item | B-roll / screen recording / demo | One key detail |
| Takeaway | 0.8-1.5s | Face or static card | Short verb phrase |

## 4. Progress Elements

- **Progress bar**: top `y = 3%-4%`, height 4-6 px, accent `#E5B94C`, fills linearly across the whole runtime (not per item) so the viewer sees how much remains.
- **Number counter**: corner top-left "02 / 05" in monospace 36-40 px with 30% opacity, always visible.
- Chapter markers: a tiny tick label appears 0.5s before each new item ("next").

## 5. Visual Variety Rules

- Each item gets a **different visual treatment**: item 1 = face + text card, item 2 = B-roll, item 3 = screen recording, item 4 = split comparison, item 5 = dramatic close-up.
- Never repeat the same background card color twice in a row - alternate `#0B0B0D` obsidian and `#F4EBDD` cream cards with 70% opacity.
- Cut B-roll inside an item every 1.5-2.5s (different angles of the same subject).

## 6. Audio Structure per Item

- One consistent transition sound (subtle click/whoosh 60-120 ms) on the number slam.
- Each item's music section can slightly lift energy; last item lifts +1.5-2 dB in the music bed.
- Score per item: 1 accent SFX maximum. Not a horn on every item.
- Voice: normalize to -16 LUFS; music bed -24 to -22 LUFS under voice; master -14 LUFS / -1 dBTP.

## 7. Text Template

- Number: "01" in a 140 px display font, top-left third.
- Item title: 4-6 words max, 56-72 px bold, accent underline.
- Proof detail: 2-4 word labels near the object with 4 px stroke.

## 8. Outro

- Last item gets a final verdict line ("#4 alone saved me 3 hours") and, if possible, a **loop cut** back to item 1's visual.
- Optional CTA line for the final 1.5s, not a long "like and subscribe" speech.

## 9. Anti-Patterns

- Equal-length items with the same template (the viewer can time the pattern).
- Starting with the weakest item ("#5 is... meh").
- Number cards that also cover the subject.
- Overlapping the progress bar with Reels/TikTok top UI (keep it under the status bar, 4-6% from the top is fine on Reels but TikTok's top is occupied by the Following/POV bar - move to `y = 88%` for TikTok).
- Listing 10 tips with no proof clips for any of them.
- Repeating the number twice (voice + burned caption + number card on all three at once is noisy; pick two).

## 10. QA Checklist

1. Item durations match the weighted ladder (item 1 short, last >= 1.3x).
2. Hook names the specific standout item.
3. Each item has number -> name -> proof -> takeaway.
4. Progress indicator visible and correct.
5. Every item has a different visual treatment.
6. Exactly one accent SFX per item.
7. Final item holds >= 3s and loops cleanly.
8. Loudness -14 LUFS, true peak <= -1 dBTP.
