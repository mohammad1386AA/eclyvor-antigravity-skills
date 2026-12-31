# ECLYVOR Antigravity Skills

A curated pack of **16 skills for Google Antigravity** — custom skills built for this workspace plus high-signal open-source skills for video editing, motion graphics and web design.

Every skill lives at the standard discovery path:

```
.agents/skills/<skill-name>/SKILL.md
```

Attach this repository to Antigravity and it loads all 16 skills from the `main` branch automatically. In chat, invoke a skill by its slash command (for example `/human-editor-anti-ai-taste`, `/luxury-web-design`, `/capcut-viral-transitions`, `/frontend-design`, `/after-effects`).

---

## Cross-cutting craft — video & web

| Skill | Slash command | What it does | Source & license |
| --- | --- | --- | --- |
| **Human Editor — Anti-AI Taste** | `/human-editor-anti-ai-taste` | Flagship anti-AI-slop skill for video editing, motion graphics and web/UI: the blacklist (neon gradients, centered glowing cards, metronome cuts, emoji captions, dead-clean audio), real human editor signatures (asymmetric rhythm, J/L cuts, 16mm grain, halation, handheld micro-breathing, light/foley integration, editorial typography), human web taste, and a mandatory 10-point pre-flight self-critique. | Original skill authored for this repo |

## Web design, UI/UX & frontend

| Skill | Slash command | What it does | Source & license |
| --- | --- | --- | --- |
| **Luxury Web Design** | `/luxury-web-design` | Builds polished, responsive, agency-grade landing pages and interactive demos — dark-luxury palette, glassmorphism, RTL/Vazirmatn support, desktop + mobile QA. | Original skill authored for this repo |
| **Frontend Design** | `/frontend-design` | Anthropic's design-direction skill: distinctive typography, palette and layout choices that avoid templated "AI look" defaults, plus copywriting craft. | [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/frontend-design) · Apache-2.0 (`LICENSE.txt` included) |
| **Web Design Guidelines** | `/web-design-guidelines` | Audits UI code against Vercel's Web Interface Guidelines — accessibility, focus states, forms, animation, typography, content handling, image sizing. Terse `file:line` findings. | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines) · MIT (per repo README) |
| **Emil Design Eng** | `/emil-design-eng` | Emil Kowalski's design-engineering rules for UI motion: whether to animate, easing, duration, exits, press/hover states, popovers, modals, toasts, drawers. Ships `RECIPES.md` and `TECHNIQUES.md`. | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/main/skills/emil-design-eng) · MIT (`LICENSE` included) |
| **RTL Persian Web Polish** | `/rtl-persian-web-polish` | Persian/RTL website QA and build checklist: Vazirmatn typography, logical CSS properties, bidi/mixed Persian-English fix, Persian numerals/dates, mirrored components, mobile QA. | Original skill authored for this repo |

## Video editing, motion graphics & audio

| Skill | Slash command | What it does | Source & license |
| --- | --- | --- | --- |
| **Viral Shortform Editing** | `/viral-shortform-editing` | High-retention vertical editing craft: 0–1.5s hook, 2–3.5s pattern interrupts, kinetic captions, meme/SFX timing, −14 LUFS loudness, export and contact-sheet QA. | Original skill authored for this repo |
| **After Effects (ExtendScript / Motion Graphics)** | `/after-effects` | Adobe After Effects automation and motion design: ES3-safe ExtendScript (`.jsx`), expressions cookbook, kinetic typography, 3D camera rigging, glass cards, icons, glow/vignette, MOGRT, `aerender`. Ships five reference guides. | [Vector-Prompt/after-effects-skill](https://github.com/Vector-Prompt/after-effects-skill) (base: [terminal-skills/after-effects](https://terminalskills.io/skills/after-effects)) · Apache-2.0 (`LICENSE`, `NOTICE.md` included) |
| **Remotion Video** | `/remotion-video` | Programmatic React video: `useCurrentFrame`, `interpolate`/`spring`, `<Sequence>`, audio/beat sync, parametric props, CLI & `@remotion/renderer` rendering, frame-still verification. | [iart-ai/motion-design-skills](https://github.com/iart-ai/motion-design-skills/tree/main/skills/remotion-video) · MIT (`LICENSE` included) |
| **Beat-Sync Editing** | `/beat-sync-editing` | Music-driven editing: BPM → frame math, cut-on-action, match/J/L cuts, speed ramps, pacing arcs, and a frame-accurate edit-timing plan for NLE, Remotion or AE. | [iart-ai/motion-design-skills](https://github.com/iart-ai/motion-design-skills/tree/main/skills/beat-sync-editing) · MIT (`LICENSE` included) |
| **CapCut-Style Viral Transitions** | `/capcut-viral-transitions` | CapCut-style transitions and effects with FFmpeg recipes: whip-zoom, zoom punch, zoom bounce, white flash, RGB split/glitch, camera shake, shake zoom, speed ramps, beat-locked workflow and QA. | Original skill authored for this repo |
| **FFmpeg Kinetic Captions** | `/ffmpeg-kinetic-captions` | Viral animated captions in ASS/FFmpeg: word-grow, karaoke fill, CapCut-style word pop/bounce, spring physics, shake, typewriter, platform timing profiles. Includes a generator reference. | [JosiahSiegel/claude-plugin-marketplace](https://github.com/JosiahSiegel/claude-plugin-marketplace/tree/main/plugins/ffmpeg-effects/skills/ffmpeg-kinetic-captions) · MIT (`LICENSE` included) |
| **FFmpeg Essentials** | `/ffmpeg-essentials` | Core FFmpeg/ffprobe recipes: trim, join, convert, resize, compress, speed, fades, audio extraction, GIFs, subtitle burn-in, troubleshooting odd dimensions/sync. | [iamaanahmad/agents-video-editing-skills](https://github.com/iamaanahmad/agents-video-editing-skills/tree/main/skills/ffmpeg-essentials) · MIT (`LICENSE` included) |
| **Audio Mixing & Mastering** | `/audio-mixing-mastering` | Delivery-grade audio direction: mix hierarchy, dialogue repair, ducking, loudness/true-peak targets (−14 LUFS / −1 dBTP for social), stems, accessibility and final QA. | [calesthio/generative-media-skills](https://github.com/calesthio/generative-media-skills/tree/main/skills/production/audio-craft/audio-mixing-mastering) · MIT (`LICENSE` included) |
| **Color Grading & Finishing** | `/color-grading-finishing` | Color correction vs grade, color-management paths, correction workflow, shot matching, LUTs/HDR/SDR masters, skin/brand colors, generated-media artifact checklist, deliverable QA. | [calesthio/generative-media-skills](https://github.com/calesthio/generative-media-skills/tree/main/skills/production/post-production/color-grading-finishing) · MIT (`LICENSE` included) |
| **Storyboard & Previsualization** | `/storyboard-previsualization` | Shot-by-shot storyboards, animatics, camera/blocking/continuity, aspect-ratio and safe-zone planning, AI-generation prompt plans, review loops and production handoff. | [calesthio/generative-media-skills](https://github.com/calesthio/generative-media-skills/tree/main/skills/production/creative-direction/storyboard-previsualization) · MIT (`LICENSE` included) |

---

## How Antigravity loads them

Antigravity automatically discovers any folder shaped like:

```
.agents/skills/<skill-name>/SKILL.md
```

- Folder names are lowercase kebab-case and match the `name:` in each `SKILL.md` frontmatter.
- Companion reference documents and license files stay inside the same skill folder; they do not affect discovery.
- Keep this repo connected on the `main` branch — every push is picked up on the next sync, with no manual upload.

## Updating the pack

1. Edit the matching `SKILL.md` (or its `references/`) on `main` and commit.
2. For upstream skills, pull the latest `SKILL.md` from the credited repository and update its entry here if the license or content changed.
3. Keep every skill folder one level deep under `.agents/skills/` and never rename the folder without updating the frontmatter `name:`.

## Credits & licenses

- All third-party skills remain under their original licenses; each skill folder keeps the upstream `LICENSE` / `LICENSE.txt` (and `NOTICE.md` where provided).
- Original skills in this repo: `human-editor-anti-ai-taste`, `luxury-web-design`, `viral-shortform-editing`, `rtl-persian-web-polish`, `capcut-viral-transitions`.
- Upstream repositories: [anthropics/skills](https://github.com/anthropics/skills) · [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) · [emilkowalski/skills](https://github.com/emilkowalski/skills) · [Vector-Prompt/after-effects-skill](https://github.com/Vector-Prompt/after-effects-skill) · [iart-ai/motion-design-skills](https://github.com/iart-ai/motion-design-skills) · [JosiahSiegel/claude-plugin-marketplace](https://github.com/JosiahSiegel/claude-plugin-marketplace) · [iamaanahmad/agents-video-editing-skills](https://github.com/iamaanahmad/agents-video-editing-skills) · [calesthio/generative-media-skills](https://github.com/calesthio/generative-media-skills)
