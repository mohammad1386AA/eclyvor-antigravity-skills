---
name: copyright-safe-music-sourcing
description: Sources music and SFX legally for client and monetized video - license types (CC0, CC-BY, royalty-free, sync/master), platform libraries, attribution formats, checking content-ID risk and keeping a license receipt. Use before adding any track to a deliverable.
---

# Copyright-Safe Music Sourcing

Two rights exist in every track: the **composition (sync)** and the **recording (master)**. A license must cover both, for the intended use (commercial? paid ads? monetized YouTube?), or you get claims, muted audio or takedowns.

## 1. License Types at a Glance

| License | What you can do | Attribution | Risk |
| --- | --- | --- | --- |
| **CC0 / Public Domain** | anything, no credit needed | none (courtesy credit) | lowest |
| **CC-BY 4.0** | any use incl. commercial | required (title, author, source, license link) | low if credited |
| **CC-BY-SA** | commercial, derivative must be same license | required | medium (viral license) |
| **CC-BY-NC** | non-commercial only | required | high for ads/monetized |
| **CC-BY-ND** | unmodified only | required | medium (no edits) |
| **Royalty-free (paid)** e.g. Artlist/Epidemic/Musicbed | commercial per their terms | per license | low (subscription required) |
| **Platform library** (YouTube Audio Library, TikTok Commercial Music Library, Meta Sound Collection) | commercial on that platform only | usually none | low on-platform, zero off-platform |
| **Sync license from a label/publisher** | specific project | per contract | lowest, expensive |
| **Popular song without license** | - | - | Content ID claim / DMCA / mute / strike |

Key trap: a **royalty-free** track is not "free" - it's licensed under terms (often a subscription or per-project fee), and the license may exclude ads or require a receipt.

## 2. Safe Sources (check the license page each time)

| Source | Typical license | Notes |
| --- | --- | --- |
| Pixabay Music | Pixabay Content License | free for commercial, no attribution required; don't redistribute as standalone |
| Free Music Archive | per-track CC | check each track's license |
| Incompetech (Kevin MacLeod) | CC-BY 4.0 | credit required, standard format |
| Uppbeat | free tier with credit / paid | check per-track terms |
| YouTube Audio Library | YouTube-only commercial | safe for monetized YT, not for TikTok/ads off-platform |
| TikTok Commercial Music Library | TikTok Shop/ads on TikTok | only on TikTok/commercial on TikTok |
| Artlist / Epidemic / Soundstripe | paid subscription | check "commercial use" tier + keep the license PDF |
| Freesound | CC0 / CC-BY per sound | check each sound's license; filter CC0 for safety |

## 3. Attribution Format (CC-BY)

Put it in the video description (not only in the video):

```
Music: "Track Title" by Artist (https://source-url) — licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)
```

- For SFX: include a credits list in the description or a `CREDITS.txt` delivered with the project.
- For client work: deliver a `LICENSES/` folder with the source URL, license type, date downloaded and a screenshot of the license page.

## 4. Content ID Risk Check

- On YouTube: avoid uploading a track that exists in the Content ID database. Quick check: search the track on YouTube and look for "Provided to YouTube by ..." / auto-generated "Art Track" entries - those are Content ID registered.
- Unlicensed popular songs: guaranteed claim (sometimes a strike for repeat). For music collectors: YouTube mutes or blocks in some countries.
- Even "no copyright" YouTube uploads are not licenses; if the claim is registered by the label, you lose.
- For TikTok/Reels: the in-app sound library is the safe route for organic posts; commercial accounts get a smaller licensed catalog (Commercial Music Library) - check the "For business" filter.
- Paid ads: platform music libraries often do NOT cover ads; use a paid royalty-free subscription or a sync license.

## 5. Delivery Checklist per Project

1. Create `LICENSES/sources.csv`: `file, track, artist, source_url, license, license_url, date, project, platform`.
2. Save the license page as a PDF/screenshot at download time (pages change).
3. Note the allowed uses (organic only / paid ads / client commercial) and any attribution requirement.
4. Keep the original (unmodified) file + the edit.
5. For CC-BY: add the credit to the description/credits and confirm it survived upload.
6. For subscriptions: keep the subscription receipt and the download date; some services revoke access after cancellation but keep the license for delivered work (check terms).

## 6. Anti-Patterns

- "No copyright music" compilations from random YouTube channels.
- Ripped audio from a movie, TV show, trailer or a video game (even a 1-second clip).
- Using a trending song on a commercial account without confirming the commercial license.
- CC-BY-NC in a paid ad or a monetized (advertiser-supported) channel.
- Attribution only in a comment or in tiny on-screen text (must be in the description/credits).
- Streaming a paid library while the subscription has expired.
- Not checking who the artist is - a "remix" of a popular song is not licensed.
- Re-uploading a CC-BY track as your own without credit.
- Using a client's "we have a subscription" without asking for the account/license proof.

## 7. QA Checklist

1. Every track/SFX has a license logged in `sources.csv` + saved proof.
2. License covers commercial use, the platform, and (if applicable) paid ads.
3. No popular/commercial song unless sync + master are licensed.
4. CC-BY credits are in the description/credits text with links.
5. Content ID risk checked (YouTube search for auto-generated tracks).
6. Platform library sounds used only on that platform.
7. Client work: `LICENSES/` folder included in the delivery.
8. Final upload checked after publishing (no claim/mute notice).
