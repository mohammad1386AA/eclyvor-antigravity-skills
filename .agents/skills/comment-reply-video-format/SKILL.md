---
name: comment-reply-video-format
description: Turns a viewer comment into a short video reply - screenshot styling, quote-on-screen layout, how to open with the comment as hook, reply pacing, and thread-farming the next comment. Use for TikTok/Reels reply-to-comment features and comment-response videos.
---

# Comment Reply Video Format

A comment is a pre-validated hook: someone already cared enough to write it. The entire format is: **show the comment clearly for 1-2s, read it in your own words, answer with one sharp point, end asking for the next comment.**

## 1. Screenshot Styling

- Crop the comment tightly: avatar + handle + text + like count. No browser chrome, no phone status bar.
- Put it on a card: `#0B0B0D` at 90%, 16-24 px radius, 12-16 px inner padding, 1 px `#FFFFFF` at 12% border.
- Comment text size: 44-56 px on 1080-wide canvas; handle 28-32 px at 70% opacity; like count optional (skip if < 50 likes - weak social proof).
- Highlight the key phrase in the comment with an accent box `#E5B94C` at 35% opacity behind the text.
- Card position: top-center `y = 12%-35%`, never under the platform's top bar (check per app: TikTok top ~9%, Reels ~11%).

## 2. Opening (0-2.5s)

| Time | Visual | Audio |
| --- | --- | --- |
| 0-0.8s | Comment card pops in (scale 0.92 -> 1.0, 4-6 frames) | Cut-in click / subtle pop |
| 0.8-2.0s | Card holds, slight push-in | You read the comment aloud (or first 6-10 words) |
| 2.0-2.5s | Cut to you / B-roll answer | First word of the answer |

Never start with "so someone commented...". Start by *reading the comment itself*.

## 3. Answer Structure (3 beats, total 15-35s)

1. **Acknowledge in one word** ("Fair." / "Wrong." / "Good catch.") - 1s.
2. **One point**, with a proof shot (screen recording, demo, graph) - 8-18s.
3. **One-line close + next-comment trigger** ("what would you have said?" / "next one I'll rank all 5") - 2-3s.

## 4. Comment Selection Rules

- Choose comments with **tension**: disagreement, a common misconception, a specific question, or an emotional reaction.
- Never reply to a low-effort "🔥" comment - zero info.
- Reply to an existing reply thread only if it adds a second layer.
- Answer a question the *audience* asked, not a private DM.
- Blur out usernames when the comment is hostile if your brand avoids drama (see platform harassment policies).

## 5. Reading Voice

- Read the comment in **your own words**, not monotone - change tone on the quoted part.
- If the comment is long, condense to its 8-12 key words while reading.
- Caption the quote in quotation marks (different color, italic) to separate it from your words.

## 6. Visual Variety (you cannot just talk to camera for 30s)

- Alternate: comment card -> face -> proof shot -> face -> comment card (new reply).
- B-roll every 3-5s on the proof beat.
- If the reply is under 15s, one proof shot is enough.

## 7. Audio

- Quiet room tone only; no music under the first 2s (comment reading), then a low bed at -26 LUFS.
- A soft "pop" for the card appearing; nothing else.
- Normalize voice -16 LUFS; master -14 LUFS integrated, -1 dBTP.

## 8. Thread-Farming (the next video)

- End by quoting the next comment **in the caption or pinned comment**: "part 2 replying to @..." .
- Keep a running list: comment text, likes, reply idea, fit score 1-5.
- Best candidates for part 2: the comment with the most likes you skipped, or the strongest disagreement on part 1.

## 9. Anti-Patterns

- Reading the comment with a robotic TTS voice (kills authenticity; if TTS is required, use a natural, sentence-level voice, not word-by-word).
- The comment card covering your face on the answer cut.
- 40+ seconds of talking with no proof shot.
- Answering a private DM as if it were a comment without blurring the sender.
- Replying to comments that are just self-promo.
- Ignoring a top comment to reply to a low-likes one (breaks social proof).

## 10. QA Checklist

1. Comment legible on a phone at arm's length within 0.5s.
2. No platform UI overlapping the comment card.
3. Key phrase highlighted; handle and avatars visible but not dominant.
4. Answer has at least one proof shot for replies > 12s.
5. Quote read in your own voice, captioned in quotes.
6. Ends with a next-comment trigger or a loop.
7. Loudness -14 LUFS, true peak <= -1 dBTP.
