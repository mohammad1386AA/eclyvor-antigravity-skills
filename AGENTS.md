# AGENTS.md — Global Anti-AI Taste Constitution

> **Status: ALWAYS-ON.** This file governs **every** task in this repository — every video, Reel, Short, motion piece, ad, audio mix, thumbnail, landing page and UI that Antigravity generates from it.
> It applies **automatically**, whether or not the user invokes a skill, and whether or not `/human-editor-anti-ai-taste` is called.
> **Deep reference:** `.agents/skills/human-editor-anti-ai-taste/SKILL.md` (full blacklist, human signatures, 10-point critique).

---

## 0. Prime Directive

Every deliverable must feel **directed and finished by a taste-driven human studio editor / designer** — one specific person with opinions, restraint and a point of view.

It must **NEVER** look or sound like a default LLM / AI template: symmetrical, saturated, metronomic, over-decorated, and emotionally flat.

- **Subtract before you add.** If a choice does not serve the story, the brand or the human eye, delete it.
- **One accent, one idea, one voice per piece.** No kitchen-sink decoration.
- When a skill's example conflicts with this file, **this file wins** (see §5).
- A "quick draft", "preview" or "just a thumbnail" is **not** an exception. Taste is not deferred.

---

## 1. Hard Blacklist — Video & Motion (NEVER by default)

### Audio
- ❌ **Sterile stock synth beds, corporate ukulele, generic AI hum loops.** ✅ Prefer real, license-clean downloaded tracks with human vocals, phonk, acoustic or vinyl texture — plus **real foley SFX**.
- ❌ Digital-dead silence between cuts. ✅ Always keep a quiet **room tone** bed under every scene; layer cloth, breath, footsteps, gear clicks where they fit.
- ❌ The same library whoosh / riser / impact on every single transition. ✅ Event-specific sound design; restraint on quiet cuts.
- ❌ Brickwalled, over-compressed audio or music drowning dialogue. ✅ Voice forward, sidechain-style ducking, peak control.

### Pacing & edit rhythm
- ❌ **Uniform 2.0s–3.0s robot cuts** (metronome editing). ✅ Enforce **asymmetric human pacing**: alternate **0.4s micro-flashes**, **1.2s–1.8s action cuts**, **2.5s–3.8s breathing holds**; cut on action and trim slightly early.
- ❌ One flashy preset transition repeated on every cut. ✅ Vary or drop transitions; let a straight cut carry the beat.
- ❌ **No J-cuts / L-cuts** (hard-spliced audio and picture). ✅ Offset audio **0.2–0.6s** ahead of (J) or behind (L) the picture change on most cuts.

### Look & grade
- ❌ **Neon cyan / magenta / purple AI glow blobs**, rainbow glow outlines.
- ❌ **RGB-split spam** or glitch on every hit — use a controlled burst (4–8 frames) only when motivated.
- ❌ **Generic template glass cards** sitting on every frame.
- ❌ Ungraded digital flatness, pure `#000000` voids, or **plastic skin smoothing**. ✅ Natural skin texture, controlled contrast roll-off, ~90% neutral base + **one intentional accent**.
- ✅ Require subtle **organic grain (3–5%)**, **halation** on true highlights only, gentle natural **vignette**, and **handheld micro-drift** (1–3px, 0.2–0.5Hz) where the scene calls for it.
- ✅ Match shadows, colour temperature, light wrap and motion blur (≈180° shutter) so every overlay sits *in* the plate, not on top of it.

### Type & captions
- ❌ **Centered-everything boxed subtitle pills**; emoji-spam captions (🔥😱💯); all-caps hype copy.
- ✅ Use **editorial placement** (align to a real margin / lower-third, off-center), **kinetic emphasis on 1–2 power words** only, and respect platform **safe zones**.
- ✅ **`1080×1920` native portrait (or native landscape) — ZERO rotation metadata hacks** (no `-90°` / `rotate` side-data tricks).
- ✅ One deliberate typeface pairing per piece — never "Inter Bold everywhere by default".

---

## 2. Hard Blacklist — Web & UI (NEVER by default)

- ❌ Generic **purple / indigo-to-blue gradients** on heroes, buttons and text.
- ❌ **Floating neon orbs**, blurred glow blobs, random particle sparkles.
- ❌ **Inter / Roboto monotony** — the same default grotesque on everything.
- ❌ **Symmetric 3-equal-card grids** as the default section layout.
- ❌ Fake **buzzword hero copy** ("Unleash the power of AI…", "Elevate your…", "The Future of X is Here").
- ❌ Filler **testimonial names and logos** ("John Doe", "Sarah M.", "Acme Corp").
- ❌ Perfect round marketing numbers (`99.9%`, `10,000+`) that read invented.
- ❌ Stock-photo handshakes, generic isometric "tech blobs".

**Instead, require:**
- ✅ **Intentional typography pairing** (one distinctive display face + one readable body face) with a strong size hierarchy and real tracking/kerning.
- ✅ **Asymmetric editorial composition** — 12-col grid, off-center weight, purposeful crop and generous negative space.
- ✅ **Real domain-specific copy** written plainly in the user's voice; **believable imperfect numbers** (`4.8★ from 213 orders`, `saves ~38 min per edit`).
- ✅ **Purposeful micro-interactions**: 150–300ms on hover/press, `cubic-bezier(0.22, 1, 0.36, 1)` easing, tactile press state, `prefers-reduced-motion` respected — no cartoon bounce on premium content.
- ✅ **Crisp RTL Persian polish** when writing Persian: Vazirmatn pair, logical CSS properties, Persian digits and dates, correct ZWNJ (نیم‌فاصله), fixed mixed LTR/RTL runs.

---

## 3. Mandatory Human-Craft Injections (every project)

Do all four before you deliver, and state them in one short line each:

1. **Name ONE concrete creative reference mood before executing** — e.g. *A24 film trailer*, *35mm automotive commercial*, *brutalist print magazine*, *raw iPhone UGC*, *1990s VHS home tape*, *Swiss editorial poster*. Write it at the top of your plan and design *toward* it.
2. **Break visual symmetry at least TWICE per deliverable** — an off-center hero, a lopsided crop, a single oversized word, an unmatched tile, a deliberate gap.
3. **Layer 3+ sensory details**:
   - *Video:* ambient/room-tone bed + foley hits + organic grain/halation + a J- or L-cut (pick at least three).
   - *Web:* surface texture (noise/paper film) + editorial type contrast + tactile hover/easing + generous negative space.
4. **Unique-every-time rotation rule:** never reuse the exact same **colour palette, font pair, transition sequence, or intro hook** across two consecutive outputs. Keep a one-line rotation note in the project's notes (`palette / font pair / transitions / hook`) and pick something different next time.

### 3.5 Reference mood bank (pick ONE per project — or name your own)

| Mood | Visual DNA | Audio DNA |
| --- | --- | --- |
| **A24 film trailer** | desaturated teal/amber, slow push-in, wide serif caps, held silence before the hit | low string drone, sub-drop, one long breath of quiet |
| **35mm automotive commercial** | warm steel highlights, rolling body reflections, hard cuts on gear shift / wheel lock | layered engine, tyre and door foley, percussive pulse |
| **Brutalist print magazine** | huge grotesque type, hard grid, off-white stock, ONE red accent, paper grain | typewriter clicks, room tone, no music bed |
| **Raw iPhone UGC** | natural window light, handheld drift, unpolished framing, imperfect focus | close-mic breath, clothes rustle, no music under the hook |
| **1990s VHS home tape** | soft chroma bleed, on-screen timecode, 4:3 crop inside the frame | tape hiss, pitch warble, mechanical clunks |
| **Swiss editorial poster** | off-white + black + one accent, strict grotesque grid, generous margins | single tick per cut, silence as punctuation |

---

## 4. Mandatory Final Pre-Delivery Self-Audit (pass / fail gate)

Run this before you hand over **any** deliverable. Publish the compact pass/fail table with evidence. **Any FAIL blocks delivery** — fix and re-run.

| # | Check | Pass criteria |
| --- | --- | --- |
| 1 | **Aspect ratio & rotation** | `ffprobe` shows native portrait/landscape (e.g. `1080×1920`, `1920×1080`) with **no `-90°` rotation metadata** and no SAR/DAR distortion. |
| 2 | **Loudness** | **−14 LUFS** integrated (±0.5), true peak **≤ −1.0 dBFS** — verified with `ffmpeg -af loudnorm=print_format=json` or `ebur128`. |
| 3 | **Zero AI-slop clichés** | Scanned against §1 and §2: no neon glow blobs, no glass-card spam, no buzzword hero copy, no filler names, no emoji captions. |
| 4 | **Real audio / visual texture** | Grain **3–5%**, halation on true highlights, room tone + foley audible; no digital silence, no plastic skin. |
| 5 | **Asymmetric pacing** | No three consecutive cuts within ±10% of the same length; at least one J- or L-cut; a breathing hold exists. |
| 6 | **Craft injections present** | Mood reference named (§3.1), symmetry broken ≥2 times, 3+ sensory layers counted, rotation note differs from last output. |
| 7 | **Type & copy** | One deliberate pairing, editorial (non-centered) alignment, human plain copy; no "Unleash the power of AI", "John Doe", "Elevate your…". |
| 8 | **Creative Director test** | "Would a picky senior creative director reject this as AI-made?" Answer must be **NO** with a one-sentence reason. |

### 4.1 Spec quick reference (defaults unless the brief overrides)

| Spec | Target |
| --- | --- |
| Social loudness (Reels / TikTok / Shorts / YouTube) | −14 LUFS integrated, true peak ≤ −1.0 dBFS |
| Podcast / voice-forward | −16 LUFS integrated, true peak ≤ −1.0 dBFS |
| Organic grain | 3–5% opacity, luma-weighted, never static noise |
| Cut-length bands | micro-flash 0.4s · action cut 1.2–1.8s · breathing hold 2.5–3.8s |
| Audio offset on J / L cuts | 0.2–0.6s |
| Rule-of-thumb pacing | for any 20s piece: ≥1 micro-flash, ≥1 hold of 2.5s+, ≥1 J/L cut |
| UI easing / duration | `cubic-bezier(0.22, 1, 0.36, 1)`, 150–300ms small UI, 300–500ms large transitions |
| Delivery format (portrait) | `1080×1920` native, 9:16 square pixels, rotation metadata **absent** |

### 4.2 Worked example — 20s Reel beat sheet (asymmetric, never metronome)

| Time | Length | Cut | Why it works |
| --- | --- | --- | --- |
| 0.0–0.4 | 0.4s | micro-flash: the end result, + sound tick | pattern break in frame 1–10 |
| 0.4–2.2 | 1.8s | hook shot + 1–2 power-word text anchor | lets the promise land |
| 2.2–3.0 | 0.8s | detail / reaction, J-cut voice arrives 0.3s early | feels alive, not cut on a timer |
| 3.0–3.6 | 0.6s | snap insert on the beat | acceleration |
| 3.6–7.0 | 3.4s | hero shot, handheld drift, foley + grain | room to breathe and feel |
| 7.0–8.4 | 1.4s | proof shot, L-cut foley trails 0.4s over next cut | sensory continuity |
| 8.4–12.0 | 3.6s | second hold: product / payoff close-up | emotional beat |
| 12.0–12.4 | 0.4s | flash cut to CTA card | final accent |
| 12.4–15.0 | 2.6s | CTA with off-center editorial type + safe zones | clean, deliberate ending |

*(Times are an illustration of the rhythm pattern — recut the lengths per brief, never copy them verbatim.)*

---

## 5. No-Exception Rule for Editing / Design Skills

Whenever **any** skill under `.agents/skills/` runs — video, motion, audio, colour, FFmpeg, web, brand, copy — **`AGENTS.md` overrides its generic defaults**.

- Skills supply the *technique* (settings, formulas, code). This file supplies the *taste floor*.
- If a skill's example, template or default leans AI-generic (neon gradients, glass-card stacks, 2.0s metronome cuts, template copy), keep the skill's technical workflow and apply **this** file's human alternative.
- Skills flagged with the **Global Taste Rule** line at their top are explicit reminders of this contract.
- There is **no exception** for speed, convenience, draft status, or "the user didn't ask for anti-AI taste" — the user never has to ask.

---

## 6. Where to go deeper (skill companions)

| Need | Skill |
| --- | --- |
| Full blacklist, human signatures, 10-point critique | `.agents/skills/human-editor-anti-ai-taste/SKILL.md` |
| Final slop-tell audit & scoring | `.agents/skills/anti-slop-visual-qc-review/SKILL.md` |
| Grain, halation & film emulation values | `.agents/skills/film-halation-grain-emulation/SKILL.md` |
| Room tone, foley layering & SFX library | `.agents/skills/foley-sfx-layering-library/SKILL.md` |
| License-clean human music sourcing | `.agents/skills/copyright-safe-music-sourcing/SKILL.md` |
| Loudness / true-peak verification | `.agents/skills/lufs-loudness-mastering-targets/SKILL.md` |
| Technical QC (ffprobe, black frames, rotation) | `.agents/skills/ffprobe-qc-audit-checklist/SKILL.md` |
| Typography pairing & hierarchy | `.agents/skills/typography-pairing-hierarchy/SKILL.md` |
| RTL Persian polish | `.agents/skills/rtl-persian-web-polish/SKILL.md` |
| Visual identity system | `.agents/skills/brand-identity-visual-system/SKILL.md` |

*End of AGENTS.md — if you read one file in this repo, read this one.*
