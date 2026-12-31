# ECLYVOR Antigravity Skills

![skills](https://img.shields.io/badge/skills-126-E5B94C?style=flat-square) ![new](https://img.shields.io/badge/new-110-E5B94C?style=flat-square) ![license](https://img.shields.io/badge/license-MIT%20%2B%20Apache--2.0-0B0B0D?style=flat-square)

A curated pack of **126 skills for Google Antigravity** — 16 curated/open-source skills for video editing, motion graphics and web design, plus **110 original studio-grade skills** authored for this repo (short-form editing, commercial ads, After Effects/motion/3D, FFmpeg automation, color & audio, web/frontend and client delivery).

Every skill lives at the standard discovery path:

```
.agents/skills/<skill-name>/SKILL.md
```

Attach this repository to Antigravity and it loads all 126 skills from the `main` branch automatically. In chat, invoke a skill by its slash command (for example `/hook-first-3-seconds`, `/ae-expressions-toolkit`, `/ffmpeg-platform-export-presets`, `/dark-luxury-landing-pages`, `/anti-slop-visual-qc-review`).

---

> ## 🧭 Always-on — AGENTS.md Global Anti-AI Taste Constitution
>
> **Root [`AGENTS.md`](./AGENTS.md) is the repo's mandatory, always-on taste layer.** Every video, edit, motion piece, audio mix, thumbnail and website Antigravity builds from this repo reads it **automatically** — you do **not** need to invoke `/human-editor-anti-ai-taste` for it to apply.
>
> - **Prime Directive:** every deliverable must feel directed and finished by a taste-driven human studio editor/designer — never like a default LLM/AI template.
> - **Hard blacklists** for video/motion (corporate synth beds, metronome 2–3s cuts, neon glow blobs, RGB-split spam, boxed centered captions, ungraded flatness / plastic skin, rotation-metadata hacks) and for web/UI (purple-indigo gradients, neon orbs, Inter/Roboto monotony, symmetric 3-card grids, "Unleash the power of AI…" hero copy, "John Doe" testimonials).
> - **Mandatory craft injections:** name one concrete creative reference mood, break symmetry twice per deliverable, layer 3+ sensory details, and rotate palette / font pair / transitions / hook every time.
> - **8-point pass/fail pre-delivery self-audit** (native aspect ratio without `-90°` rotation metadata, −14 LUFS & ≤ −1.0 dBFS peak, zero AI-slop clichés, real texture, asymmetric pacing, and the senior creative-director test).
> - **No-exception rule:** whenever any skill under `.agents/skills/` runs, `AGENTS.md` overrides generic defaults. The 26 highest-traffic core skills carry a **Global Taste Rule** pointer to it at the top.

---

## Part A — Curated skills (16)

### Cross-cutting craft — video & web

| Skill | Slash command | What it does | Source & license |
| --- | --- | --- | --- |
| **Human Editor — Anti-AI Taste** | `/human-editor-anti-ai-taste` | Flagship anti-AI-slop skill for video editing, motion graphics and web/UI: the blacklist (neon gradients, centered glowing cards, metronome cuts, emoji captions, dead-clean audio), real human editor signatures (asymmetric rhythm, J/L cuts, 16mm grain, halation, handheld micro-breathing, light/foley integration, editorial typography), human web taste, and a mandatory 10-point pre-flight self-critique. | Original skill authored for this repo |

### Web design, UI/UX & frontend

| Skill | Slash command | What it does | Source & license |
| --- | --- | --- | --- |
| **Luxury Web Design** | `/luxury-web-design` | Builds polished, responsive, agency-grade landing pages and interactive demos — dark-luxury palette, glassmorphism, RTL/Vazirmatn support, desktop + mobile QA. | Original skill authored for this repo |
| **Frontend Design** | `/frontend-design` | Anthropic's design-direction skill: distinctive typography, palette and layout choices that avoid templated "AI look" defaults, plus copywriting craft. | [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/frontend-design) · Apache-2.0 (`LICENSE.txt` included) |
| **Web Design Guidelines** | `/web-design-guidelines` | Audits UI code against Vercel's Web Interface Guidelines — accessibility, focus states, forms, animation, typography, content handling, image sizing. Terse `file:line` findings. | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines) · MIT (per repo README) |
| **Emil Design Eng** | `/emil-design-eng` | Emil Kowalski's design-engineering rules for UI motion: whether to animate, easing, duration, exits, press/hover states, popovers, modals, toasts, drawers. Ships `RECIPES.md` and `TECHNIQUES.md`. | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/main/skills/emil-design-eng) · MIT (`LICENSE` included) |
| **RTL Persian Web Polish** | `/rtl-persian-web-polish` | Persian/RTL website QA and build checklist: Vazirmatn typography, logical CSS properties, bidi/mixed Persian-English fix, Persian numerals/dates, mirrored components, mobile QA. | Original skill authored for this repo |

### Video editing, motion graphics & audio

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

## Part B — ECLYVOR studio skills (110)

Original skills authored for this repo. Each one has YAML frontmatter (`name`, `description`), concrete numbers/formulas/code, anti-patterns and a QA checklist — no stubs, no scripts, no binaries.

### 1. Viral Short-Form Editing & Social Hooks
*تدوین وایرال عمودی، قلاب و ریتم*

| Skill | Slash command | What it does | خلاصهٔ فارسی |
| --- | --- | --- | --- |
| **hook-first-3-seconds** | `/hook-first-3-seconds` | Triple-hook design for the first 0–3s: timing tables, punch-in recipes and A/B hook variants. | طراحی سه‌لایهٔ سه ثانیهٔ اول ویدیو (تصویر، گفتار، متن) با جدول زمان‌بندی فریم‌به‌فریم و نسخه‌های تست A/B. |
| **retention-curve-editing** | `/retention-curve-editing` | Reads retention graphs, maps cliffs to exact frames and applies matched edit fixes. | خواندن نمودار نگهداشت مخاطب و تبدیل هر ریزش به یک اصلاح مشخص تدوین. |
| **talking-head-jump-cut-pacing** | `/talking-head-jump-cut-pacing` | Jump-cut pacing, cover shots, room-tone continuity and natural breath handling. | ریتم کات‌های پرشی، پوشش با پانچ‌این و برش بدون بریدن نفس یا آسیب به کلمات. |
| **podcast-clip-extraction** | `/podcast-clip-extraction` | Scores transcript moments, cuts 30–60s vertical clips and frames two speakers. | انتخاب لحظه‌های طلایی پادکست با امتیازدهی و برش کلیپ عمودی از مصاحبهٔ دو نفره. |
| **split-screen-retention-edits** | `/split-screen-retention-edits` | Crop math for facecam + gameplay, active-speaker highlighting and sync rules. | چیدمان دو تصویره (فریم تقسیم‌شده) با محاسبهٔ دقیق برش و هایلایت گویندهٔ فعال. |
| **green-screen-commentary-edit** | `/green-screen-commentary-edit` | Chroma-key settings, spill cleanup, background dimming and commentary rhythm. | حذف پس‌زمینهٔ سبز، رفع هاله و چیدمان ویدیوی واکنش روی کلیپ منبع. |
| **pov-storytelling-reel** | `/pov-storytelling-reel` | POV beat sheet, first-person shot language, silence beats and loop endings. | ساخت ریلز روایی اول‌شخص با ضرب‌آهنگ داستانی و پایان لوپ‌شونده. |
| **before-after-reveal-edit** | `/before-after-reveal-edit` | Matched before/after framing, wipe/snap reveal timing and honest contrast rules. | تدوین رونمایی «قبل/بعد» با هم‌ترازی دقیق قاب و لحظهٔ ضربهٔ بصری. |
| **listicle-reel-architecture** | `/listicle-reel-architecture` | Weighted ladder for 3/5/7/10-item reels, progress elements and per-item structure. | ساختار ویدیوی فهرستی (۳ تا ۱۰ مورد) با چیدمان سنجیدهٔ وزن هر مورد. |
| **comment-reply-video-format** | `/comment-reply-video-format` | Comment screenshot styling, reply pacing and thread-farming the next comment. | ساخت ویدیوی پاسخ به کامنت با استایل اسکرین‌شات و ریتم پاسخ کوتاه. |
| **tiktok-shop-ugc-ad** | `/tiktok-shop-ugc-ad` | Problem-hook-demo-CTA UGC ad structure, safe zones and disclosure rules. | ساخت تیک‌تاک شاپ یو‌جی‌سی با قلاب مشکل، دموی محصول و دعوت به خرید. |
| **reels-safe-zone-framing** | `/reels-safe-zone-framing` | Exact 1080×1920 safe-zone maps for Reels, TikTok, Shorts and Snapchat. | نقشهٔ دقیق نواحی امن تصویر در ریلز، تیک‌تاک، شورتس و اسنپ‌چت. |
| **youtube-shorts-loop-engineering** | `/youtube-shorts-loop-engineering` | Frame-accurate seamless loops: visual match, audio seam and loop-bait lines. | ساخت لوپ بی‌درز در شورتس با تطابق فریم آخر و اول و اتصال صوتی. |
| **meme-timing-sound-punchlines** | `/meme-timing-sound-punchlines` | Comedy beat grid, SFX ducking and frame-accurate punchline placement. | زمان‌بندی دقیق افکت‌های صوتی در موقعیت شوخی و جدا کردن پانچ لاین. |
| **speed-ramp-velocity-curves** | `/speed-ramp-velocity-curves` | Hill/cliff speed curves, keyframe maps and interpolation limits. | منحنی‌های سرعت (اسلو‌مو و اسپید رَمپ) با کلیدفریم و محدودهٔ ایمن. |
| **whip-pan-match-cut-craft** | `/whip-pan-match-cut-craft` | Direction-matched whip pans, 4–8 frame blur timing and motion match cuts. | تدوین «ترنزیشن زِپ‌شونده» (وایپ‌پن) و کات‌های منطبق بر حرکت. |
| **text-behind-subject-masking** | `/text-behind-subject-masking` | Roto/luma-matte workflows to place big type behind a subject. | قرار دادن متن پشت سوژه با روتوسکوپی و ماسک روشنایی. |
| **faceless-documentary-shorts** | `/faceless-documentary-shorts` | Archival sourcing, narration choices, map beats and citation overlays. | ساخت شورت مستندمانند بدون چهره با آرشیو، نقشه و روایت. |

### 2. Commercial Ads, Luxury & Niche Editing
*تبلیغات، لاکچری و سبک‌های خاص*

| Skill | Slash command | What it does | خلاصهٔ فارسی |
| --- | --- | --- | --- |
| **luxury-perfume-watch-ad** | `/luxury-perfume-watch-ad` | Dark obsidian-gold spots: slow reveals, macro texture, restrained serif type. | تبلیغ لوکس عطر و ساعت با ریتم آهسته، لایتینگ کم‌نور و تایپوگرافی ظریف. |
| **automotive-car-edit-cinema** | `/automotive-car-edit-cinema` | Engine sound design, cool steel grade, roll-by and gear-shift cuts. | تدوین سینمایی خودرو با صدای موتور، گرید فولادی و کات روی تعویض دنده. |
| **streetwear-fashion-lookbook-edit** | `/streetwear-fashion-lookbook-edit` | Outfit cycles cut to bars, flash cuts, detail montage and bold type. | تدوین لوک‌بوک استریت‌ویر با چرخه‌های لباس هم‌زمان با بیت. |
| **real-estate-property-tour-reel** | `/real-estate-property-tour-reel` | Room order, gimbal moves, stat strips and agent CTA cards. | تور ملک عمودی با ترتیب اتاق‌ها، نوار آماری و کارت تماس مشاور. |
| **restaurant-food-macro-reel** | `/restaurant-food-macro-reel` | Macro texture shots, ASMR-led cuts, warm appetising grade. | ریلز غذایی ماکرو با صدای واقعی سرخ‌شدن و گرید گرم و اشتهابرانگیز. |
| **fitness-gym-hype-edit** | `/fitness-gym-hype-edit` | Beat-synced lift cuts, rep counters, shake/flash accents and honest progress. | تدوین ورزشی پرانرژی با کات هم‌زمان با وزنه و گریت سینمایی. |
| **tech-saas-product-launch-video** | `/tech-saas-product-launch-video` | Launch structure, UI zooms, callout labels and sound design for SaaS. | ویدیوی معرفی محصول نرم‌افزاری با زوم روی رابط کاربری و برچسب قابلیت‌ها. |
| **app-demo-walkthrough-video** | `/app-demo-walkthrough-video` | Step-by-step device demos: cursor, tap rings, zoom choreography and SRT. | آموزش گام‌به‌گام اپ با نشانگر لمس، زوم هدایت‌شده و زیرنویس. |
| **gaming-montage-kill-sync** | `/gaming-montage-kill-sync` | Kill-on-beat syncing, micro-zoom punches and HUD cleanup. | کلیپ‌های گیمینگ با هم‌زمان‌سازی کیل روی بیت و پاک‌سازی رابط بازی. |
| **esports-trailer-hype-cut** | `/esports-trailer-hype-cut` | Three-act esports trailers: riser-to-drop, name slams and lower thirds. | ترییلر ای‌اسپورت سه‌پرده‌ای با نام‌کارت بازیکنان و رایزر تا دراپ. |
| **music-video-beat-director** | `/music-video-beat-director` | Song section mapping, lip-sync workflow and performance/narrative cross-cutting. | کارگردانی تدوین موزیک‌ویدیو بر اساس ساختار آهنگ و لپ‌سینک دقیق. |
| **wedding-cinema-highlight-reel** | `/wedding-cinema-highlight-reel` | Vow-driven storytelling, warm film grade and emotional pacing. | خلاصهٔ عروسی سینمایی بر پایهٔ عهد و سخنرانی‌ها با گرید گرم. |
| **travel-film-sound-design** | `/travel-film-sound-design` | Location ambience beds, music arc and colour journey across scenes. | فیلم سفر با طراحی صدای محیط، قوس موسیقی و گرید هر مقصد. |
| **jewelry-macro-glint-reel** | `/jewelry-macro-glint-reel` | Sparkle timing, focus pulls, reflection sweeps and dark velvet sets. | ریلز ماکروی جواهر با درخشش کنترل‌شده و فوکوس‌پول روی نگین. |
| **skincare-beauty-editorial-ad** | `/skincare-beauty-editorial-ad` | Texture swatches, dewy glow grade, honest claims and editorial type. | تبلیغ ادیتوریال اسکین‌کر با بافت‌های ماکرو و گرید پوست طبیعی. |
| **event-aftermovie-recap** | `/event-aftermovie-recap` | Day-arc structure, crowd audio, speaker lower thirds and next-event CTA. | ریکپ رویداد با صدای جمعیت، لایهٔ نام سخنرانان و کارت رویداد بعدی. |

### 3. After Effects, Motion Graphics & 3D
*افترافکت، موشن‌گرافیک و سه‌بعدی*

| Skill | Slash command | What it does | خلاصهٔ فارسی |
| --- | --- | --- | --- |
| **ae-expressions-toolkit** | `/ae-expressions-toolkit` | Copy-paste expressions for wiggle, loops, auto-fit text, counters and rigs. | مجموعهٔ اکسپرشن‌های آمادهٔ افترافکت برای حرکت، تایپوگرافی و ریگ دوربین. |
| **ae-kinetic-typography-pro** | `/ae-kinetic-typography-pro` | Text animators, word stagger, overshoot springs and Persian type rules. | تایپوگرافی متحرک حرفه‌ای با انیمیتور متن و ریتم هم‌زمان با گفتار. |
| **ae-glassmorphism-ui-cards** | `/ae-glassmorphism-ui-cards` | Frosted-glass card stack, blur/reflection layers and CSS-equivalent specs. | ساخت کارت‌های شیشه‌ای مات با لایه‌بندی درست و معادل CSS. |
| **ae-logo-reveal-animations** | `/ae-logo-reveal-animations` | Mask draw, shape build-on, 3D rotate and timing for logo stings. | رونمایی لوگو با ماسک‌درو، ساخت شکل و تایمینگ دقیق. |
| **ae-lower-thirds-broadcast** | `/ae-lower-thirds-broadcast` | Broadcast lower-thirds: grid, legibility, long names and RTL variants. | لایهٔ نام پخش‌تلویزیونی با گرید استاندارد و نسخهٔ راست‌به‌چپ. |
| **ae-camera-rig-3d-parallax** | `/ae-camera-rig-3d-parallax` | 2.5D parallax from stills, camera rigs, DOF and Z-space type. | پارالاکس دو‌ونیم‌بعدی از عکس ثابت با ریگ دوربین و عمق میدان. |
| **ae-monitor-screen-replacement** | `/ae-monitor-screen-replacement` | Mocha corner-pin tracking, glass reflections and motion-blur matching. | جایگزینی صفحهٔ مانیتور با رابط واقعی و تطبیق بازتاب و بلور. |
| **ae-speed-graph-easing-curves** | `/ae-speed-graph-easing-curves` | Graph editor values: ease-out, expo, overshoot and the speed curve library. | مقادیر دقیق منحنی سرعت و easing در گراف افترافکت. |
| **ae-glitch-rgb-split-fx** | `/ae-glitch-rgb-split-fx` | RGB split, strip displacement, scanlines and hit-timed glitch bursts. | افکت گلیچ و جدایش رنگ با زمان‌بندی کوتاه و کنترل‌شده. |
| **ae-liquid-transitions-morph** | `/ae-liquid-transitions-morph` | Gooey merge, liquid wipes, shape morphs and turbulent displacement. | ترنزیشن مایع و مورفینگ شکل با ادغام گویی و جابه‌جایی متلاطم. |
| **ae-particle-dust-atmosphere** | `/ae-particle-dust-atmosphere` | Floating dust layers, depth blur, light response and render budget. | لایه‌های گرد و غبار معلق با عمق میدان و پاسخ به نور صحنه. |
| **ae-map-route-animation** | `/ae-map-route-animation` | Flat basemaps, trim-path route draw, pins and camera zooms. | انیمیشن مسیر روی نقشه با ترسیم تدریجی و پین مبدا/مقصد. |
| **remotion-data-chart-videos** | `/remotion-data-chart-videos` | Animated bar/line/donut charts and counters in Remotion with export presets. | ویدیوی نمودار داده در Remotion با انیمیشن دقیق و خروجی آماده. |
| **remotion-saas-explainer** | `/remotion-saas-explainer` | Series-based SaaS promos with UI mockups, props for variants and VO sync. | ویدیوی توضیحی محصول با Remotion و ماک‌آپ‌های کدنویسی‌شده. |
| **blender-product-turntable-3d** | `/blender-product-turntable-3d` | Turntable rig math, studio lights, PBR materials and loop settings. | چرخش ۳۶۰ درجهٔ محصول در بلندر با نور استودیویی و متریال درست. |
| **blender-lighting-studio-setup** | `/blender-lighting-studio-setup` | Three-point light sizes/power, HDRI shaping, contact shadows and look-dev. | نورپردازی استودیویی در بلندر با تنظیمات دقیق کندل‌پاور و سایه. |
| **lottie-web-micro-animations** | `/lottie-web-micro-animations` | Lottie export limits, optimization, player setup, triggers and reduced motion. | میکروانیمیشن وب با Lottie شامل بهینه‌سازی و تریگرهای تعاملی. |
| **svg-path-draw-motion** | `/svg-path-draw-motion` | Stroke-dashoffset path draws, pathLength normalization, GSAP stagger and scrub. | انیمیشن ترسیم مسیر SVG با نرمال‌سازی طول و اسکرول‌اسکراب. |

### 4. FFmpeg, Encoding, Subtitles & Automation
*فاواِف‌امپگ، کدگذاری، زیرنویس و اتوماسیون*

| Skill | Slash command | What it does | خلاصهٔ فارسی |
| --- | --- | --- | --- |
| **ffmpeg-vertical-crop-reframe** | `/ffmpeg-vertical-crop-reframe` | 16:9 → 9:16 crop math, pan-follow expressions, blur-fill and split layouts. | تبدیل افقی به عمودی با برش، تعقیب سوژه و پس‌زمینهٔ محو. |
| **ffmpeg-batch-render-pipeline** | `/ffmpeg-batch-render-pipeline` | Resumable, logged, parallel batch renders with manifests and failure lists. | خط تولید رندر گروهی مقاوم با اجرای موازی، لاگ و ازسرگیری. |
| **ffmpeg-platform-export-presets** | `/ffmpeg-platform-export-presets` | Per-platform H.264/AAC presets, bitrate/CRF choices and loudness targets. | تنظیمات خروجی آماده برای هر پلتفرم با bitrate و بلندی صوتی درست. |
| **ffmpeg-alpha-overlay-compositing** | `/ffmpeg-alpha-overlay-compositing` | PNG/WebM/ProRes overlays, time-gated enables, chroma key and alpha output. | ترکیب لایه‌های شفاف، گذاشتن لوگو/زیرنویس موقت و خروجی آلفا. |
| **ffmpeg-stabilization-denoise** | `/ffmpeg-stabilization-denoise` | Two-pass vidstab, hqdn3d/nlmeans tuning and the correct filter order. | لرزش‌گیری دوربین دو مرحله‌ای و نویزگیری با ترتیب درست فیلترها. |
| **ffmpeg-frame-interpolation-slowmo** | `/ffmpeg-frame-interpolation-slowmo` | minterpolate settings, speed-ramp math and artifact avoidance. | اسلو‌موی نرم با درون‌یابی حرکت و اجتناب از آرتیفکت. |
| **ffmpeg-waveform-audiogram** | `/ffmpeg-waveform-audiogram` | showwaves/showfreqs audiogram layouts for vertical and square formats. | ساخت آدیوگرام (موج صدا) عمودی و مربع برای پادکست و موسیقی. |
| **ffmpeg-auto-silence-remover** | `/ffmpeg-auto-silence-remover` | silencedetect + segment cutting with padding to avoid clipped words. | حذف خودکار سکوت‌ها با دقت بالا و بدون بریدن کلمات. |
| **srt-ass-karaoke-styling** | `/srt-ass-karaoke-styling` | ASS karaoke \k/\kf tags, style headers and word-level highlight timing. | استایل زیرنویس ASS با هایلایت کاراوکه‌ای کلمه‌به‌کلمه. |
| **persian-arabic-rtl-subtitles** | `/persian-arabic-rtl-subtitles` | RTL shaping, ZWNJ, mixed Latin/number bidi and font/rendering checks. | زیرنویس فارسی/عربی راست‌به‌چپ با نیم‌فاصله و اصلاح اعداد و علائم. |
| **ffprobe-qc-audit-checklist** | `/ffprobe-qc-audit-checklist` | Automated technical QC: streams, loudness, black/freeze/silence detectors. | بازرسی فنی خودکار خروجی: کدک، بلندی، فریم سیاه و فریز. |
| **whisper-transcript-edit-workflow** | `/whisper-transcript-edit-workflow` | Whisper word timestamps → cut lists, karaoke ASS and cleanup rules. | استفاده از رونویسی Whisper برای لیست برش و زیرنویس هم‌زمان. |

### 5. Color Grading, Audio Design & Mixing
*تصحیح رنگ، طراحی صدا و میکس*

| Skill | Slash command | What it does | خلاصهٔ فارسی |
| --- | --- | --- | --- |
| **film-halation-grain-emulation** | `/film-halation-grain-emulation` | Highlight halation, luma-weighted grain and organic softness values. | هالیشن فیلمی، دانهٔ لوماسنج و نرمی طبیعی روی فوتیج دیجیتال. |
| **teal-orange-cinema-grade** | `/teal-orange-cinema-grade` | Color-managed setup, skin qualifier and a controlled teal-orange split. | گرید سینمایی فیروزه‌ای‌نارنجی با محافظت از رنگ پوست. |
| **moody-obsidian-gold-grade** | `/moody-obsidian-gold-grade` | Deep neutral blacks, warm gold highlights and restricted palette. | گرید تیرهٔ ابسیدین‌طلایی با مشکی‌های عمیق و هایلایت گرم. |
| **skin-tone-protection-vectorscope** | `/skin-tone-protection-vectorscope` | Scope reading, skin line, qualifier ranges and cast fixes. | خواندن وکتورسکوپ و محافظت از رنگ پوست در طول گرید. |
| **hdr-to-sdr-tone-mapping** | `/hdr-to-sdr-tone-mapping` | zscale/tonemap pipelines for HLG/PQ to Rec.709 with checks. | تبدیل درست HDR به SDR با زنجیرهٔ zscale و tone mapping. |
| **lut-workflow-match-cameras** | `/lut-workflow-match-cameras` | Conversion vs look LUTs, ColorChecker matching and LUT generation. | مدیریت LUT و هم‌رنگ‌کردن فوتیج دوربین‌های مختلف. |
| **foley-sfx-layering-library** | `/foley-sfx-layering-library` | SFX folder taxonomy, naming, 48 kHz normalization and 3-layer recipes. | کتابخانهٔ افکت صوتی منظم و لایه‌بندی سه‌بخشی برای صدای واقعی. |
| **risers-impacts-whoosh-sync** | `/risers-impacts-whoosh-sync` | Frame offsets for risers/impacts/whooshes plus level and frequency maps. | هم‌زمان‌سازی رایزر، ضربه و ووش با فریم کات و نقشهٔ سطح صدا. |
| **phonk-bass-drop-cut-timing** | `/phonk-bass-drop-cut-timing` | BPM-to-frame math, drop detection and cowbell cut patterns. | هم‌زمان‌سازی کات‌ها با دراپ فونک و محاسبهٔ دقیق BPM به فریم. |
| **dialogue-cleanup-de-reverb** | `/dialogue-cleanup-de-reverb` | Ordered chain: de-hum, de-noise, de-reverb, EQ, compression, de-esser. | پاک‌سازی گفتار از هوم، نویز، اکو و صفیر با ترتیب درست. |
| **sidechain-ducking-music-under-voice** | `/sidechain-ducking-music-under-voice` | Ducking targets (12–14 dB), compressor settings and FFmpeg sidechain. | داک کردن موسیقی زیر گفتار با اعداد هدف و تنظیمات کمپرسور. |
| **lufs-loudness-mastering-targets** | `/lufs-loudness-mastering-targets` | Platform LUFS/true-peak targets and two-pass loudnorm verification. | اهداف بلندی LUFS برای هر پلتفرم و مسترینگ دو‌مرحله‌ای. |
| **podcast-voice-broadcast-chain** | `/podcast-voice-broadcast-chain` | Full voice chain: EQ curve, compressor, de-esser, limiter, -16 LUFS. | زنجیرهٔ صدای پادکست با EQ، کمپرسور و دی‌اِسر تا خروجی پخش. |
| **copyright-safe-music-sourcing** | `/copyright-safe-music-sourcing` | License types, attribution formats, Content ID risk and receipts. | تهیهٔ قانونی موسیقی و افکت با ثبت مجوز و کاهش ریسک کپی‌رایت. |

### 6. Web Design, Frontend & Creative UI
*طراحی وب، فرانت‌اند و رابط کاربری*

| Skill | Slash command | What it does | خلاصهٔ فارسی |
| --- | --- | --- | --- |
| **award-winning-hero-sections** | `/award-winning-hero-sections` | Asymmetric hero compositions, editorial type and restrained motion. | ساخت بخش هیرو برجسته با ترکیب‌بندی غیرمتقارن و تایپ ادیتوریال. |
| **dark-luxury-landing-pages** | `/dark-luxury-landing-pages` | Obsidian-gold design tokens, serif pairing and section rhythm. | صفحهٔ فرود تیره و لوکس با توکن‌های رنگی و ریتم بخش‌ها. |
| **bento-grid-editorial-layouts** | `/bento-grid-editorial-layouts` | Asymmetric bento grids with tile hierarchy and responsive collapse. | چیدمان بنتو با سلسله‌مراتب کاشی‌ها و واکنش‌گرید در موبایل. |
| **scroll-driven-storytelling-web** | `/scroll-driven-storytelling-web` | Section storyboards, sticky scenes and scroll-linked animation budgets. | روایت اسکرولی با صحنه‌های چسبنده و بودجهٔ عملکرد. |
| **gsap-scrolltrigger-choreography** | `/gsap-scrolltrigger-choreography` | Timelines, pinning, scrub, matchMedia and React cleanup patterns. | کوریوگرافی اسکرول با GSAP ScrollTrigger و تایم‌لاین‌های پین‌شده. |
| **framer-motion-page-transitions** | `/framer-motion-page-transitions` | AnimatePresence, shared layoutId and Next.js App Router integration. | ترنزیشن بین صفحات با Framer Motion و انتقال عناصر مشترک. |
| **css-glass-and-noise-textures** | `/css-glass-and-noise-textures` | Glass surfaces, edge highlights, feTurbulence grain and fallbacks. | بافت شیشه و نویز در CSS با لایه‌بندی درست و افت بازدهی کم. |
| **typography-pairing-hierarchy** | `/typography-pairing-hierarchy` | Pairing rules, modular scale, measure/leading and Persian/Latin typesetting. | جفت‌کردن فونت، مقیاس تایپ و سلسله‌مراتب خوانا برای فارسی و لاتین. |
| **responsive-mobile-first-polish** | `/responsive-mobile-first-polish` | Breakpoints, fluid clamp, iOS safe areas and touch-target polish. | بهینه‌سازی موبایل‌محور با breakpoint، safe-area و هدف لمسی درست. |
| **ecommerce-product-page-cro** | `/ecommerce-product-page-cro` | Above-the-fold PDP order, gallery, trust signals, sticky CTA and schema. | بهینه‌سازی صفحهٔ محصول برای فروش با گالری، قیمت شفاف و CTA. |
| **portfolio-case-study-showcase** | `/portfolio-case-study-showcase` | Case study page structure, media presentation and outcome framing. | صفحهٔ نمونه‌کار با ساختار مشکل، فرایند، نتیجه و رسانه‌های مناسب. |
| **interactive-pricing-calculator-ui** | `/interactive-pricing-calculator-ui` | Pricing tiers, usage sliders, live estimates and accessible states. | جدول قیمت تعاملی و ماشین‌حساب مصرف با تخمین زندهٔ قیمت. |
| **micro-interactions-button-states** | `/micro-interactions-button-states` | All 7 button states, timings, easing and tactile press feedback. | میکرواینتراکشن‌ها و هفت حالت دکمه با زمان‌بندی و لمس دقیق. |
| **loading-skeletons-perceived-speed** | `/loading-skeletons-perceived-speed` | Skeleton rules, shimmer, progressive loading and CLS-safe placeholders. | اسکلتون لودینگ، شیمر و بارگذاری تدریجی برای کاهش حس انتظار. |
| **web-accessibility-wcag-audit** | `/web-accessibility-wcag-audit` | WCAG 2.2 AA audit: contrast, keyboard, semantics, forms and ARIA pitfalls. | بازرسی دسترس‌پذیری WCAG با کنتراست، کیبورد و معناشناسی درست. |
| **core-web-vitals-performance** | `/core-web-vitals-performance` | LCP/INP/CLS diagnosis, budgets and concrete fix recipes. | بهینه‌سازی Core Web Vitals با بودجه‌بندی و راه‌حل‌های مشخص. |
| **tailwind-design-token-system** | `/tailwind-design-token-system` | CSS-variable tokens mapped to Tailwind theme, dark mode and cleanup rules. | سیستم توکن Tailwind با متغیرهای CSS و حالت تیره. |
| **webgl-shader-hero-backgrounds** | `/webgl-shader-hero-backgrounds` | Single-quad shaders, DPR caps, pause/fallbacks and text-contrast scrims. | پس‌زمینهٔ شیدر WebGL با محدودیت عملکرد و نسخهٔ جایگزین. |

### 7. Branding, Copywriting, Strategy & Client Delivery
*برندسازی، کپی‌رایتینگ و تحویل به مشتری*

| Skill | Slash command | What it does | خلاصهٔ فارسی |
| --- | --- | --- | --- |
| **brand-identity-visual-system** | `/brand-identity-visual-system` | Logo rules, palettes, type, imagery, motion signature and a one-page guide. | سیستم هویت بصری برند: لوگو، رنگ، تایپ، تصویر و حرکت. |
| **youtube-thumbnail-high-ctr** | `/youtube-thumbnail-high-ctr` | Thumbnail archetypes, 3–5 word text, 168px legibility test and A/B testing. | طراحی تامبنیل یوتیوب با خوانایی در اندازهٔ کوچک و تست A/B. |
| **instagram-carousel-design** | `/instagram-carousel-design` | Slide architecture (hook/value/CTA), 1080×1350 typography and export. | طراحی کاروسل اینستاگرام با ساختار اسلایدهای قلاب، ارزش و CTA. |
| **video-ad-scriptwriting-aida** | `/video-ad-scriptwriting-aida` | AIDA/PAS beats, 2.5 words/sec budget, hook variants and claim rules. | نگارش اسکریپت تیزر با ساختار AIDA/PAS و بودجهٔ کلامی دقیق. |
| **cold-dm-client-pitch-editor** | `/cold-dm-client-pitch-editor` | Research-first 3-line DMs, sample-first technique and follow-up sequences. | پیام سرد حرفه‌ای برای جذب مشتری با ساختار سه‌خطی و پیگیری منظم. |
| **portfolio-curation-for-clients** | `/portfolio-curation-for-clients` | Choosing 5–7 pieces, 45–60s showreel specs and client matching. | انتخاب و چیدمان نمونه‌کار مناسب هر مشتری و ساخت شوریل کوتاه. |
| **creative-brief-intake-template** | `/creative-brief-intake-template` | Client intake brief: goals, deliverables, revisions, rights and red flags. | فرم بریف خلاق برای گرفتن اطلاعات کامل پروژه پیش از قیمت‌دهی. |
| **client-revision-workflow** | `/client-revision-workflow` | Time-coded feedback, round limits, version naming and sign-off protocol. | مدیریت حرفه‌ای اصلاحات مشتری با دورهای مشخص و نسخه‌بندی. |
| **pricing-retainer-packages-editor** | `/pricing-retainer-packages-editor` | Unit rates, three-tier packages, retainer terms and raising rates. | قیمت‌گذاری، بسته‌های سه‌سطحی و قرارداد ماهانه برای تدوینگر. |
| **seo-metadata-youtube-reels** | `/seo-metadata-youtube-reels` | Titles, descriptions, chapters, hashtags and bilingual metadata. | نوشتن عنوان، توضیحات و فصل‌بندی سئوشده برای یوتیوب و ریلز. |
| **conversion-copywriting-headlines** | `/conversion-copywriting-headlines` | Headline formulas, specificity ladder, CTA formulas and A/B plans. | کپی‌رایتینگ تیتر و CTA با فرمول‌های تبدیل و تست A/B. |
| **iranian-freelance-proposal-fa** | `/iranian-freelance-proposal-fa` | Persian proposal structure, pricing presentation and payment terms. | نوشتن پراپوزال فارسی با ساختار، قیمت شفاف و شرایط پرداخت. |
| **story-driven-case-study-copy** | `/story-driven-case-study-copy` | Situation/complication/action/result narratives with honest numbers. | نگارش کیس‌استادی داستانی با روایت مشکل، راه‌حل و نتیجهٔ عددی. |
| **anti-slop-visual-qc-review** | `/anti-slop-visual-qc-review` | Slop-tell checklist, 10-point critique and final fix priority order. | بازبینی نهایی ضد‌کارهای کلیشه‌ای با چک‌لیست و امتیازدهی ۱۰ موردی. |

---

## How Antigravity loads them

Antigravity automatically discovers any folder shaped like:

```
.agents/skills/<skill-name>/SKILL.md
```

- Folder names are lowercase kebab-case and match the `name:` in each `SKILL.md` frontmatter.
- Companion reference documents and license files stay inside the same skill folder; they do not affect discovery.
- Keep this repo connected on the `main` branch — every push is picked up on the next sync, with no manual upload.
- **`AGENTS.md` at the repo root is the session-wide instruction file:** it is read automatically for the whole workspace and applies to every generation, independently of which skill (if any) is invoked. Skills set the technique; `AGENTS.md` sets the taste floor.

## Updating the pack

1. Edit the matching `SKILL.md` (or its `references/`) on `main` and commit.
2. For upstream skills, pull the latest `SKILL.md` from the credited repository and update its entry here if the license or content changed.
3. Keep every skill folder one level deep under `.agents/skills/` and never rename the folder without updating the frontmatter `name:`.

## Credits & licenses

- Part A third-party skills remain under their original licenses; each folder keeps the upstream `LICENSE` / `LICENSE.txt` (and `NOTICE.md` where provided).
- Part A original skills in this repo: `human-editor-anti-ai-taste`, `luxury-web-design`, `viral-shortform-editing`, `rtl-persian-web-polish`, `capcut-viral-transitions`.
- Part B (110 skills) are original work authored for this repo, released under the same terms as the repo.
- Upstream repositories: [anthropics/skills](https://github.com/anthropics/skills) · [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) · [emilkowalski/skills](https://github.com/emilkowalski/skills) · [Vector-Prompt/after-effects-skill](https://github.com/Vector-Prompt/after-effects-skill) · [iart-ai/motion-design-skills](https://github.com/iart-ai/motion-design-skills) · [JosiahSiegel/claude-plugin-marketplace](https://github.com/JosiahSiegel/claude-plugin-marketplace) · [iamaanahmad/agents-video-editing-skills](https://github.com/iamaanahmad/agents-video-editing-skills) · [calesthio/generative-media-skills](https://github.com/calesthio/generative-media-skills)
