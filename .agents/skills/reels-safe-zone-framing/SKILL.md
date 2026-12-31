---
name: reels-safe-zone-framing
description: Exact safe-zone maps for 9:16 video across Instagram Reels, TikTok, YouTube Shorts and Snapchat - where captions, logos, subject faces and CTAs can sit, pixel numbers for 1080x1920, and a cross-platform master framing that survives a multi-app export.
---

# Reels / Shorts / TikTok Safe-Zone Framing

The same 1080x1920 video is covered by different UI on every app. Design inside the **intersection** of all safe zones so one master export works everywhere, and put per-platform UI-adjacent text (CTA, stickers) only in the master edit for that platform.

## 1. 1080x1920 Safe-Zone Map (px from top-left)

| Region | Reels | TikTok | YouTube Shorts | Snapchat Spotlight |
| --- | --- | --- | --- | --- |
| Top UI block | 0-130 px | 0-160 px | 0-140 px | 0-150 px |
| Right action rail | x 940-1080, y 900-1560 | x 900-1080, y 820-1560 | x 930-1080, y 1000-1560 | x 930-1080, y 900-1550 |
| Bottom caption/UI | y 1580-1920 | y 1540-1920 | y 1600-1920 | y 1550-1920 |
| Left edge | 0-40 px | 0-48 px | 0-36 px | 0-40 px |
| **Safe core box** | **50-930 x, 140-1560 y** | **60-900 x, 170-1520 y** | **50-920 x, 150-1580 y** | **50-920 x, 160-1530 y** |

**Master safe core = x 60-900, y 170-1520** (840 x 1350 px). Keep faces, captions, logos and key product action inside it.

## 2. Zone Allocation for a Master Edit

| Zone | y (px) | Use |
| --- | --- | --- |
| Top margin | 0-170 | nothing (per-platform UI) |
| Header | 170-300 | series title, episode #, disclosure |
| Subject | 300-950 | face / product hero; eyes on ~380-420 |
| Caption band | 1000-1320 | 2-4 word captions, 56-72 px |
| CTA band | 1340-1500 | CTA text only |
| Bottom margin | 1560-1920 | nothing |

Captions are placed at `y = 1000-1320` (52-68% of height), not the classic 70-75% - that low band is covered by Reels' username/caption and TikTok's caption text.

## 3. Platform-Specific Overrides

- **TikTok**: the bottom caption of the uploader sits around y 1600-1760; the right rail starts higher (y ~ 840). Move captions up 40-60 px vs Reels if making a TikTok-native variant.
- **Reels**: "Audio" ticker at y ~ 1740; the right side icons occupy 940-1080 from y ~ 950.
- **Shorts**: the title/description is collapsed over the bottom-left; the right rail is mostly like/comment/share from y ~ 1100.
- **Snapchat**: top-left profile icons; bottom has the reply bar.

## 4. Subject Framing Rule

- Place the eyes at **38-42% of frame height** (y ~ 730-800 px) for talking heads; leave the top 20% for a headline.
- Center the subject horizontally at x = 480-540 on mobile; when you need a caption beside the face, shift the subject to the left third (x ~ 380) and put text on the right (max x 880).
- Any object you point at must be inside x 60-900, y 170-1520. If your arrow points to an edge, it points into UI.

## 5. Verification Overlay

Overlay a test PNG on the timeline: a red 2 px rectangle at the safe core (60,170,840,1350), a yellow band at y 1560-1920, an orange band at x 900-1080 for the right rail. Toggle it on for every caption/logo/CTA placement; export without it.

Generate one with FFmpeg drawbox (preview only):

```bash
ffmpeg -i cut.mp4 -vf "drawbox=x=60:y=170:w=840:h=1350:color=red@0.9:t=3,drawbox=x=0:y=1560:w=1080:h=360:color=yellow@0.35:t=fill,drawbox=x=900:y=820:w=180:h=740:color=orange@0.35:t=fill" -c:a copy preview_safe.mp4
```

## 6. Cross-Platform Export Set

| File | Canvas | Notes |
| --- | --- | --- |
| `master_safe_9x16.mp4` | 1080x1920 | Everything inside safe core |
| `tiktok_9x16.mp4` | 1080x1920 | Captions +40 px up, CTA at 1400 |
| `reels_9x16.mp4` | 1080x1920 | CTA at 1440, cover frame chosen |
| `shorts_9x16.mp4` | 1080x1920 | Title in top header band 190-290 |
| `square_feed_1x1.mp4` | 1080x1080 | Crop center on subject; captions inside 100-980 |

## 7. Anti-Patterns

- Captions at y = 1600 ("I can't read them" - Reels caption covers them).
- Logo/watermark pinned bottom-right (always behind the share icon).
- Full-bleed 16:9 letterboxed into 9:16 (all safe zones destroyed; 60% of the frame is black bars).
- Key text within 30 px of any UI edge.
- Assuming letterboxed horizontal footage can use the full 9:16 height.
- Ignoring status bar in screen recordings (shows battery/clock; crop it).

## 8. QA Checklist

1. Every text element is inside x 60-900, y 170-1520.
2. Eyes at 38-42% height for talking heads.
3. Preview overlay shows no overlap of text or logo.
4. Per-platform variants exported where CTA/UI differs.
5. 1:1 feed crop keeps subject head and text in the 100-980 box.
6. No element in the right rail x 900-1080, y 820-1560.
7. Watch the exported video in the actual app once (upload as draft) before delivery.
