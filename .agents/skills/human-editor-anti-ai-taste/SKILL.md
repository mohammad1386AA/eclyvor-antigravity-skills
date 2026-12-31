---
name: human-editor-anti-ai-taste
description: >-
  Makes video edits, motion graphics, and web/UI visuals look made by a real
  human editor with taste — not by an AI. Use whenever you edit video, build
  motion graphics, design a webpage/UI, write captions or on-screen copy, pick
  colors, typography, pacing, transitions, sound design, or assets, and before
  delivering any visual output. Contains the anti-AI-slop blacklist, real
  human editor signatures (rhythm, J/L cuts, organic grain, light/foley),
  editorial web taste, and a mandatory 10-point pre-flight self-critique.
---
> **Global Taste Rule:** Always enforce root [AGENTS.md](../../../AGENTS.md) — anti-AI-slop, asymmetric human pacing, organic texture, zero template clichés.

# Human Editor — Anti-AI Taste

The goal is not "clean" or "polished". The goal is **believable**: the result
should read like one specific person with opinions made it, on purpose, with
restraint. AI defaults are recognizable because they are *symmetrical,
saturated, metronomic, over-decorated, and emotionally flat*. Every rule below
exists to break one of those defaults.

Use this skill on **both** sides of your work:

- **Video editing & motion graphics** (Premiere / After Effects / DaVinci / FFmpeg / Remotion)
- **Web & UI visual design** (landing pages, portfolios, dashboards, components)

> Rule zero: **subtract before you add.** If a choice does not serve the
> story, the brand, or the human eye, delete it. Decoration is not design.

---

## 1. Anti-AI-Slop Blacklist — What to NEVER Do Automatically

If you catch yourself about to do any of these without a deliberate reason
from the brief, stop and choose the human alternative.

### Color & light
- ❌ Generic **neon purple → cyan → gold** gradient slapped on everything
  (titles, buttons, borders, backgrounds, glow). It is the #1 AI signature.
- ❌ Rainbow glow outlines around text, cards, or logos.
- ❌ Pure `#000000` void backgrounds with one floating glowing object in the
  middle of nowhere — lifeless, sterile, "3D render on black".
- ❌ Blown-out bloom that eats edges and makes everything look like a phone
  commercial from 2016.
- ❌ More than **1 intentional accent color** competing for attention. Aim for
  ~90% neutral / muted base + one accent that actually means something.

### Layout & composition
- ❌ Floating **symmetrical glowing rounded cards** centered on screen by
  default. Real editors and designers compose with an anchored grid, off-center
  weight, or a purposeful crop — not "card in the middle with drop shadow".
- ❌ Dead-center everything, equal margins, equal sizes, everything the same
  visual weight.
- ❌ Template grids with identical tiles and zero hierarchy — no hero, no
  rhythm, no breathing room.
- ❌ Fake "vector monitor" / "abstract tech blob" / generic isometric
  illustrations standing in for real footage, real product shots, or real
  photography.
- ❌ Stock-photo handshake / fake dashboard / generic "team smiling" imagery.

### Motion & pacing
- ❌ Robotic, dead-even cut lengths: **2.0s / 2.0s / 2.0s / 2.0s**. Metronome
  editing is an instant tell.
- ❌ Every transition the same flashy preset (constant zoom-punch, constant
  whip, constant glitch).
- ❌ Bouncy, cartoonish overshoot (`back.out` springs that wobble like a toy)
  on serious or premium content.
- ❌ Constant subtle "breathing" zoom on every single shot, or fake jittery
  camera shake that looks like a broken handheld.
- ❌ Meaningless floating particles, drifting bokeh dots, and random light
  streaks added just to "make it feel dynamic".

### Type & copy
- ❌ Spammy emoji captions (🔥🔥😱💯) and emoji used as decoration in
  headlines.
- ❌ Repeating the **identical headline** in subtitle pills, chapter cards,
  and captions — redundant and robotic.
- ❌ All-caps hype copy: *"Boost Your Future 10X with Revolutionary AI"*,
  *"Unlock the Power of…"*, *"Elevate Your…"*, *"The Future of X is Here"*.
- ❌ Em-dash-stuffed, buzzword-stacked AI prose. Write like a person talking.
- ❌ Word-by-word rainbow karaoke captions when the content is calm/editorial.
- ❌ Fonts that don't match the mood: Inter Bold everywhere because it's the
  default, instead of a deliberate grotesque / serif / editorial face.

### Sound
- ❌ Digital-dead silence between cuts — no room tone, no air.
- ❌ Same whoosh/riser/impact library hit on every single transition.
- ❌ Over-compressed, brickwalled, harsh audio; loud music drowning dialogue.

---

## 2. Real Human Video Editor Signature

Think like a working editor in Premiere / After Effects / DaVinci — someone
who cuts on **feeling**, not on a timer.

### 2.1 Asymmetric rhythm & organic pacing
- Vary cut lengths **naturally and unevenly**. Example arc for a 20s piece:
  - `0.4s` micro-hit (open on motion/impact) →
  - `1.8s` hold (let the idea land) →
  - `0.9s` breath (quick reaction / detail) →
  - `0.6s` snap →
  - `3.2s` hero shot (room to breathe and feel).
- **Cut on action / cut slightly early.** Trim the tail before a movement
  finishes — anticipation feels alive. Or hold **2–4 frames past the beat**
  when the emotion calls for it (a slow turn, a laugh, a drop).
- Build a **micro-swing**: let the rhythm speed up, slow down, then land — like
  a sentence has commas and a period. Never a flat metronome.
- Match cut energy to content: fast-cut a montage, **hold longer** on the
  emotional beat or the one shot that sells the product.
- Beat-sync when music drives it, but let picture breathe off-beat at least
  once or twice.

### 2.2 J-cuts & L-cuts everywhere
- Bring **audio/foley/voice 0.2–0.6s before** the picture changes (J-cut) so
  the next scene is "heard" before it's seen.
- Let outgoing audio trail **0.2–0.5s** over the incoming shot (L-cut).
- Overlap ambience and music beds across cuts instead of hard-splicing every
  channel together.
- Off-screen dialogue/narration over B-roll is a human staple — use it.

### 2.3 Real optical texture
- Subtle **16mm / 35mm film grain** — light and alive, opacity roughly
  `3–8%`, *never* heavy static noise that looks like a filter.
- Gentle **highlight halation / soft bloom** only on true highlights (windows,
  practicals, specular), not a global glow.
- Slight **chromatic edge falloff** (1–2px on high-contrast edges) — barely
  perceptible.
- Tiny **natural lens vignette** (subtle corner fall-off, not a black tunnel).
- **Handheld micro-breathing**: slow low-frequency drift (Perlin/sine, ~1–3px,
  0.2–0.5Hz) — the camera is alive, not shaken. Real handheld has intent; fake
  shake is jittery and random.
- Optional: faint gate weave / tiny focus breathing on hero shots.

### 2.4 Physical light & compositing integration
- Match **shadow blackness**: set blacks of inserted elements to match the
  plate, don't drop pure-black UI on a lifted filmic plate.
- Match **color temperature** and white balance between layers, shots, and
  overlays. A warm key light must warm the graphics sitting in that scene.
- Fake **ambient screen flicker** onto surrounding desk, hands, walls, and
  reflections when a monitor/phone is the light source — this is what sells
  a composite as real.
- **Realistic glass reflections** and refraction on UI/device mockups.
- Match **motion blur shutter angle** to the live footage (the ~180° rule:
  blur length ≈ half the frame interval). Smooth-after-effects motion with no
  blur next to real footage screams "composite".
- Add contact shadows and light wrap so elements sit *in* the scene, not on it.

### 2.5 Human foley & room tone
- **Always** layer a quiet **room tone** bed under every scene — silence should
  never sound digital-dead.
- Add **cloth / clothing movement**, soft **breath**, quiet **camera/gear
  clicks**, footsteps, paper, mouse clicks — the sound of a real space.
- Use **authentic risers and sub-drops** tastefully, not one library whoosh on
  every cut.
- Keep dialogue/voice **forward and clear**; music sits under it (duck with a
  real sidechain feel, not a flat volume drop).
- Sound design follows the edit: a soft tick on a cut, a subtle whoosh on a
  whip, nothing on a quiet cut — restraint is part of the sound.

### 2.6 Understated, editorial typography
- Use **crisp real fonts**: a proper grotesque (Neue Haas / Helvetica Now /
  General Sans / Söhne feel), a serif (Editorial New / Canela / GT Sedona
  feel), or a clean mono for labels. Pick by mood, not by default.
- **Left-aligned or asymmetric** grid placement — align to a real margin or
  third line, not dead-center.
- **Generous negative space**; let type breathe.
- **Tight, deliberate kerning**; strong size hierarchy (one clear hero, small
  supporting labels).
- **Restrained color**: 90% neutral (off-white / warm gray / charcoal on a
  muted base) + **1 intentional accent**.
- Subtle caption styling — no rainbow word-by-word coloring on editorial
  content; small lower-third or quiet subtitle bar, not a glowing pill.

---

## 3. Real Human Web & Visual Taste

The same philosophy applies to websites, landing pages, and UI.

- **Editorial asymmetry over centered symmetry.** Use a real grid (12-col),
  let content start left or off-center, break the grid on purpose once, and
  give heroes and sections clear negative space and a breathing rhythm.
- **Real photography / real imagery over synthetic vector blobs.** Use actual
  product shots, real textures, authentic context. When only illustration is
  possible, commission-style bespoke shapes with restraint — never generic
  "tech isometric blob".
- **Restrained palette.** Mostly neutral base + one accent with meaning.
  Avoid default purple/cyan/gold gradients. Use contrast purposefully.
- **Typography carries the brand.** One distinctive display face + a clean
  readable body face, strong hierarchy, comfortable line-length (~60–75 chars),
  real kerning and tracking on display sizes.
- **Crisp contrast & legible hierarchy.** Strong primary CTA, quiet secondary
  CTA — not five equally loud buttons.
- **Natural micro-interactions.** Physical spring / ease-out damping
  (`cubic-bezier(0.22, 1, 0.36, 1)`, `ease-out`), durations ~150–300ms for
  small UI, 300–500ms for larger transitions. **No bouncy cartoonish
  overshoot** on premium/serious design. Respect `prefers-reduced-motion`.
- **Copy that sounds like a person wrote it.** Specific, concrete, believable.
  No hype buzzwords, no "Revolutionary 10X AI-powered future". Say what the
  thing does and who it's for in plain language. Real microcopy: honest buttons
  ("Get the template", "See pricing"), honest empty states.
- **Details that show a human hand:** subtle texture/paper/noise at 2–4%,
  uneven but intentional spacing variation, real dates and real names (or
  clearly marked placeholders), tiny imperfections in alignment that feel
  composed rather than sloppy.
- **Dark ≠ neon.** If using a dark theme, use a rich warm/cool charcoal
  (`#0E0F12`, `#14161A`), not pure black with glow; use quiet elevated
  surfaces and hairline borders.
- **Motion in web follows physics** — springs, inertia scroll, ease-out
  entrances, real cursor-aware hover. Never bouncing keyframes on every card.

---

## 4. Mandatory Pre-Flight Self-Critique

Before delivering **any** video or webpage, run this 10-point test honestly.
If any answer is "yes" or "maybe", fix it before shipping.

1. **Does it look AI-generated at a glance?** Show it in your mind (or via
   screenshot / contact sheet) from a stranger's eyes. If anything screams
   "template / AI", change it.
2. **Contact-sheet check (video):** export a frame contact sheet
   (e.g. `ffmpeg` tile filter or screenshot grid). Look at 12–20 frames: is
   there variety in framing, scale, and energy, or does every frame look the
   same? Are there any dead/empty frames? Any awkward crops?
3. **Rhythm audit:** look at the cut list / timeline lengths. If there are
   three or more identical durations in a row, vary them. Is there a build, a
   turn, and a landing?
4. **Cut motivation:** does every cut happen on an action, a word, a beat, or
   a motivation? Remove cuts that happen for no reason.
5. **Audio texture check:** is there room tone, foley, breath, and overlap
   (J/L cuts)? Or does it sound digital-dead and library-generic? Check
   loudness (social ≈ −14 LUFS, true peak ≤ −1 dBTP).
6. **Light & composite check:** do inserted elements match black level,
   color temperature, motion blur, and receive ambient light/flicker/reflections?
   Any pure-black cutout floating over a filmic plate?
7. **Asset realism check:** any generic vector blob, fake stock photo, broken
   image, placeholder box, or "tech illustration" that could belong to any
   brand? Replace with real/bespoke imagery or remove.
8. **Palette & glow check:** more than one accent color fighting? Neon
   purple/cyan/gold gradients? Rainbow glow outlines? Heavy bloom or pure-black
   void? Dial back to 90% neutral + one accent.
9. **Type & copy check:** is headline copy specific and human, or hype-speak?
   Any repeated headlines, emoji spam, rainbow karaoke captions on calm
   content, default-font laziness, or center-everything layout?
10. **The one-person test:** could you name a specific human editor or
    designer who would sign this — or does it look like it came off a conveyor
    belt? If it's the conveyor belt, make one bold, restrained, *intentional*
    choice that makes it theirs.

---

## Quick Reference — AI Default vs. Human Choice

| Cue | AI default | Human choice |
| --- | --- | --- |
| Cut length | 2.0s / 2.0s / 2.0s | 0.4 → 1.8 → 0.9 → 3.2 (varied) |
| Transition | Same flashy preset every cut | Cut on action; J/L cuts; occasional intentional effect |
| Audio | Dead silence between cuts | Room tone + foley + breaths, overlapping beds |
| Texture | Clean digital or heavy filter | Light grain, gentle halation, subtle vignette |
| Color | Neon purple→cyan→gold everywhere | 90% neutral + 1 meaningful accent |
| Layout | Centered glowing rounded card | Anchored grid, asymmetric weight, negative space |
| Type | Default bold Inter, center, glow | Deliberate face, left-grid, restrained color |
| Motion | Bouncy cartoon overshoot | Physical ease-out / spring damping |
| Copy | "Revolutionary 10X AI Future" | Specific, plain, human |
| Assets | Vector blob / fake stock | Real photo / bespoke imagery / real footage |
| Camera | Frozen tripod or fake jitter | Slow handheld micro-breathing |

---

## How to Apply (workflow)

1. **Read the brief for intent and audience first.** Taste serves purpose.
2. **Plan against the blacklist.** Note the 1–2 AI habits most tempting for
   this task and explicitly choose the human alternative.
3. **Build with restraint.** Start neutral; add only what earns its place.
4. **Run the 10-point self-critique** on the actual output (screenshots /
   contact sheet / audio check). Fix every "yes".
5. **Deliver with one clear human signature** — the thing a person remembers.

The sign of success: a viewer doesn't think *"nice edit"* or *"nice site"*.
They think **"someone made this."** That is the whole job.
