---
name: portfolio-case-study-showcase
description: Structures and designs portfolio case study pages that win clients - problem/role/process/result narrative, media presentation (video embeds, before/after sliders), metric framing, credibility and CTA. Use for video editors, designers and studios.
---

# Portfolio Case Study Showcase

A client doesn't buy "I edited a video" - they buy **"you understand my problem and you can prove you solved it before."** Each case study is a 5-8 minute read structured for a busy decision-maker who skims.

## 1. Page Structure

| Section | Content | Length |
| --- | --- | --- |
| Hero | Project name, client/type, one-line outcome, hero media (video/vertical mockup) | 1 screen |
| Snapshot | 4 facts: Role, Timeline, Deliverables, Result | 4 items |
| The brief | Who the client is, what they needed, the constraint (budget/deadline/brand) | 80-150 words |
| Problem / insight | The specific problem + the insight that shaped the creative | 100-200 words |
| Approach | Your process in 3-4 steps (not a software list) | 150-250 words |
| The work | 3-6 media pieces with captions explaining the choice | media-first |
| Results | Concrete metrics or qualitative outcome; before/after | 4-6 bullet points |
| Reflection | One line on what you'd improve/learn (shows maturity) | 1-2 sentences |
| CTA | "Have a similar project? Let's talk" + link | 1 block |

## 2. Writing Rules

- Headline: outcome-first ("3x longer average view time for a 12-video launch" not "Video edit for Acme").
- Short paragraphs (2-4 lines), scannable subheads, bold key phrases.
- Use "I" or "we" consistent with the studio identity.
- Every claim has evidence: numbers (if client-shareable), quotes, or visible work.
- Avoid: tool lists as value ("I used Premiere, After Effects"), showing process without insight, generic adjectives ("visually stunning", "engaging").
- If metrics aren't shareable: use qualitative results ("the client signed 3 more episodes") or proxies (view counts if public).

## 3. Media Presentation

- **Hero video**: muted autoplay loop (4-8 s, <= 3 MB WebM/MP4) with poster; click to play with sound; respect `prefers-reduced-motion`.
- **Vertical (9:16) work**: show inside a phone frame (CSS, not a screenshot) on a neutral background; 2-3 pieces side by side on desktop, swipe on mobile.
- **Before/after slider**: an accessible range input or draggable handle (keyboard arrow support) - label both sides clearly.
- **Breakdown strip**: 3-4 frames showing the edit decisions (raw -> cut -> captions -> grade) with tiny captions.
- Embeds: lazy-loaded `<video>` or Vimeo/YouTube facade (`lite-vimeo`/`lite-youtube`) for performance; captions available.
- Image specs: 16:9 or 4:5, 1600-2000 px wide, WebP/AVIF, `width/height` set; no heavy parallax.

## 4. Results Framing

Pick the 3 metrics that matter to the client's stage:
| Goal | Metric |
| --- | --- |
| Reach | views, watch time, avg % viewed, shares |
| Engagement | comments, saves, CTR to link |
| Conversion | leads, add-to-cart, sign-ups, bookings |
| Speed | turnaround time, revisions rounds, cost per video |

Always add the baseline/timeframe ("avg % viewed up from 38% -> 61% across 8 reels in 3 weeks"). If it's a guess, say "estimated" or skip it.

## 5. SEO and Sharing

- `<title>`: "Project name — result | Your Name"; meta description 150-160 chars.
- OG image: 1200x630, the hero frame + project title.
- Video structured data (`VideoObject`) when applicable.
- URL slug: `/work/acme-launch-campaign` (short, stable).
- Internal links: related case studies + "All work" + contact.

## 6. Navigation and Discovery

- Work index grid: 6-12 thumbnails, 2 columns desktop / 1 mobile, hover shows project + outcome; sorting/filtering only if > 12 items.
- Thumbnail aspect 4:5 or 16:10; each card shows outcome line.
- Case study page: prev/next project links at the bottom + sticky "Back to work" on mobile.
- Reading progress bar is optional; keep a clear top nav.

## 7. Practical Constraints (Iran / international clients)

- Video hosting: self-host small loops, use Vimeo/YouTube for full pieces (clients abroad may block local hosts).
- Payment/contract info in the CTA: be clear about working remotely and accepted payment (no KYC crutches).
- Keep a downloadable PDF one-pager (10-12 pages) generated from the case study for cold emails.

## 8. Anti-Patterns

- A gallery of videos with no context ("here is my work").
- Design that hides the work (huge text, tiny video).
- Autoplaying videos with sound.
- Metrics without a baseline or timeframe.
- Every project listed as "personal project" with no client.
- 20 images at full resolution (page weight 30 MB).
- Client logos used without permission (or NDAs violated).
- No CTA on the page.

## 9. QA Checklist

1. Hero states project + outcome in one line; hero media loop <= 3 MB.
2. Snapshot: Role, Timeline, Deliverables, Result present.
3. Brief -> problem/insight -> approach -> work -> results -> reflection -> CTA all present.
4. Every media item has a caption explaining the choice.
5. Results have numbers + baseline/timeframe (or clear qualitative outcome).
6. Before/after slider is keyboard accessible.
7. Media lazy-loaded; poster set; no autoplay sound; reduced-motion respected.
8. `<title>`, meta description, OG image, slug set; JSON-LD where applicable.
9. Mobile: 390 px reads well; videos play inline; no horizontal overflow.
10. Prev/next links and a clear CTA at the end.
