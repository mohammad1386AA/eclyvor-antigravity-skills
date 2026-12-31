---
name: anti-slop-visual-qc-review
description: Runs a final anti-"AI slop" visual QC review on videos, thumbnails and landing pages - specific tells to flag (neon gradients, centered glass cards, emoji captions, metronome cuts, dead audio, template typography, generic stock), a 10-point critique and concrete fixes before delivery.
---
> **Global Taste Rule:** Always enforce root [AGENTS.md](../../../AGENTS.md) — anti-AI-slop, asymmetric human pacing, organic texture, zero template clichés.

# Anti-Slop Visual QC Review

"Slop" is output that looks made without taste: defaults, safe clichés, decoration without intent. Run this review **before** delivery, on the actual exported file, with fresh eyes - ideally after a 10-minute break and a look at the reference board.

## 1. The Slop Tells (flag anything present)

### Video / Edit
- [ ] Hook starts with a logo, fade-in, "hey guys", or black frame.
- [ ] Cuts land on a fixed metronome (every 1.5-2s) with no rhythm variation.
- [ ] Every transition is the same whip/zoom/whoosh.
- [ ] Emoji captions, rainbow highlighted words, 3 fonts on screen.
- [ ] Caption text reads word-for-word what is spoken (wasted channel) or covers the subject.
- [ ] Audio: music louder than voice, digital-zero silence between cuts, no room tone, SFX on every cut.
- [ ] Grade: one LUT on everything (orange skin / teal faces), no shot matching, crushed blacks or flat contrast.
- [ ] "AI-generated" artifacts in footage: warped hands/faces/text, morphing logos, gibberish signage, plastic skin.
- [ ] Stock B-roll that doesn't match the topic (generic city skyline for a finance tip).
- [ ] End card 4+ seconds with "like & subscribe" and no payoff loop.
- [ ] Text safe-zone violations (under the right rail/bottom bar), cut-off words.

### Thumbnail / Graphics
- [ ] Centered glass card + purple-blue gradient blob.
- [ ] "✨ New · AI-powered" badge pill; gradient text; glow on buttons.
- [ ] 3 identical feature cards with generic icons in a row.
- [ ] 7+ words at tiny sizes, text duplicated from title.
- [ ] Bento/graphic with 12 equal tiles, no hierarchy.

### Web / Landing
- [ ] Hero: centered everything + gradient blob + glass card + 3 feature cards.
- [ ] 3+ font families, 5+ weights, no consistent scale.
- [ ] Every section same padding/rhythm, no focal moments.
- [ ] Motion on every element (scroll-jacking, 3D tilt cards, typewriter headline).
- [ ] Placeholder-looking copy ("Empower your journey with seamless solutions").
- [ ] No real proof (numbers/logos/testimonials) - only adjectives.
- [ ] White-on-white / low-contrast muted text; broken mobile layout.

## 2. The 10-Point Critique (answer in writing for each deliverable)

Score each 0-2 (0 = sloppy, 1 = acceptable, 2 = intentional). Total /20; below 14 = rework.

1. **Clarity in 3s**: can a stranger say what this is and why care?
2. **One focal point**: is the eye guided to the right element first?
3. **Hierarchy**: sizes/weights/colors clearly tiered (not everything bold/big).
4. **Rhythm**: does motion/cuts vary (build, pause, payoff)?
5. **Restraint**: count the effects/colors/fonts - are any unnecessary?
6. **Craft details**: kerning/spacing, alignment on grid, clipping, safe zones, crisp assets (no upscaled blur).
7. **Audio presence**: room tone, ducking, loudness -1 dBTP, -14 LUFS.
8. **Authenticity**: real footage/records/copy vs stock/platitudes; honest claims.
9. **Consistency**: matches the brand tokens/system (colors, type, radius, easing).
10. **Finish**: all deliverables exported (aspect variants, captions/SRT), no missing end card.

## 3. Fix List Priority (do in this order)

1. Anything that hurts comprehension (hook, contrast, safe zones, legibility).
2. Anything that looks broken/AI (warped artifacts, clipping, banding, audio clicks).
3. Hierarchy/composition (scale contrast, focal point, whitespace).
4. Restraint pass: remove elements (the fastest upgrade - delete one effect, one font, one color).
5. Craft polish (kerning, alignment, easing, grain).

## 4. Reference-Board Method

- Put 4 reference stills (from the best creators in this niche) next to 4 of your frames.
- Compare: composition density, type scale, color palette count, contrast, amount of empty space.
- You don't need to copy the reference; you need to match its **level of intentionality**.
- If your frame has 2x the elements of the reference, you're over-designing.

## 5. Second-Pass Tricks

- Watch/scroll **muted** (does the visual story work?).
- Listen **with eyes closed** (does the audio rhythm work?).
- Look at the mobile screenshot at 25% zoom (does the hero/thumbnail still read?).
- Look at the contact sheet (`ffmpeg -vf "fps=1/2,scale=270:-1,tile=5x4"`): consistent grade and rhythm across frames?
- Fresh-eyes check: open on a phone in another room after 10 minutes; the first thing that annoys you is the fix.

## 6. What "Good" Looks Like (signals of taste)

- One unexpected detail (a hand-cut mask, an odd number in the layout, a deliberate asymmetric margin).
- Whitespace that isn't fear-driven (empty is a design element).
- A limited palette (2-3 colors) + one accent.
- Typography doing the heavy lifting, with 1-2 weights.
- Sound that has air and a real foley detail.
- Pacing that breathes: fast-slow-fast, never constant.
- Copy with specifics (numbers, names, dates), not adjectives.

## 7. Anti-Patterns (of the review itself)

- Only checking technical specs (correct format, wrong taste).
- Adding more effects to "fix" a weak composition.
- Judging on the editor preview at 50% zoom instead of the exported file.
- Copying a reference's elements without understanding its hierarchy.
- Skipping the muted/eyes-closed passes.
- Approving on "it's fine" energy - use the 10-point score.
- Arguing taste with a client without offering 2 concrete options.

## 8. QA Output Format (send with the deliverable)

```
ANTI-SLOP QC - [project] - [date]
Score: 16/20 (target >= 14)
Checked: muted pass ✓  eyes-closed ✓  mobile 25% ✓  contact sheet ✓  safe zones ✓
Flags found: [list or "none"]
Fixed: [what you changed and why, 1 line each]
Accepted as-is: [intentional choices, 1 line why]
Deliverables: [list with exact filenames/specs]
```

## 9. Final Checklist

1. 10-point score >= 14/20; every 0/1 has a named fix.
2. Slop tells list scanned - zero unchecked.
3. Muted, eyes-closed, mobile-25%, contact-sheet passes done on the exported file.
4. Reference board compared; element density <= reference.
5. Restraint pass: at least one removed element considered (effect/font/color).
6. Audio: loudness -14 LUFS / -1 dBTP (or -16 podcast), room tone continuous, music ducked.
7. Safe zones, legibility at phone size, no warped AI artifacts.
8. Brand tokens consistent (colors/type/radius/easing).
9. All aspect variants + captions/SRT exported.
10. QA output block written and attached to the delivery message.
