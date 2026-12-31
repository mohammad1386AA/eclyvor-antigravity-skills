---
name: podcast-clip-extraction
description: Finds and cuts the strongest 30-60s vertical clips from a long podcast or interview - timestamp scoring rubric, transcript search patterns, vertical reframing for two speakers, auto-caption styling and hook re-recording. Use when turning a 1-2h podcast into Reels/Shorts/TikTok clips.
---

# Podcast Clip Extraction

A 90-minute episode contains 5-9 clip-worthy moments. Extract them by **scoring the transcript**, not by skimming the timeline. One clip = one idea, self-contained, with a hook in the first sentence.

## 1. Moment Scoring Rubric (score each candidate 1-5)

| Criterion | 5 = must clip | 1 = skip |
| --- | --- | --- |
| Self-contained idea | Makes sense with zero prior context | Needs 10 min of setup |
| Emotional charge | Strong opinion, laughter, shock, confession | Neutral explanation |
| Hook-able opening line | First sentence works as a hook verbatim | Buries the point at the end |
| Specificity | Contains a number, name, analogy or story | Vague platitudes |
| Quotable payload | Has a 1-sentence takeaway | Ramble without a point |

Clip only candidates scoring **>= 20/25**. Keep 5-8 per 90-min episode.

## 2. Transcript Search Patterns (find candidates fast)

Grep the transcript for:
- Numbers and money: `\$[0-9]`, `percent`, `million`, `years`
- Superlatives and conflict: "the craziest", "nobody talks about", "most people get wrong", "I disagree", "I was wrong"
- Story openers: "I remember when", "one day", "so this guy", "we almost"
- Advice/payoff: "the lesson is", "what I'd tell", "if I had to do it again"
- Laughter markers and long pauses in the diarized transcript.

Convert dialogue to `speaker,start,end,text` rows, then filter out clips where a third speaker interrupts the idea mid-flow.

## 3. Clip Structure (45s template)

| Beat | Duration | Cut rule |
| --- | --- | --- |
| Hook | 1.5-4s | Use the strongest sentence; if weak, prepend a 4-word text hook ("He almost lost $2M") |
| Context | 4-8s | One sentence of setup max; cut "as I was saying" |
| Story / build | 15-25s | Tighten: cut filler, keep every concrete detail |
| Punchline | 2-5s | Land it clean, then 0.5s beat |
| Button | 1-2s | End on a short quote or cut straight to black for loop |

## 4. Two-Speaker Vertical Framing (1080x1920)

- **Stacked split**: each speaker in a 1080x810 tile, stacked with a 20-40 px gap; top tile on the active speaker when one is silent? No - keep fixed positions and highlight the active speaker with a 3 px accent border `#E5B94C` (opacity 1.0) vs 0.25.
- **Dynamic crop**: show active speaker full-frame (scale 1.0, face 40-50% height), cut to the listener's reaction on laughing/offended beats (a "reaction cut" every 8-15s).
- **Auto-reframe**: crop a 16:9 source around the active face with `crop=w=ih*9/16` and x centered on `face_x - w/2` from face detection; clamp to frame bounds.
- Keep both speakers' name labels bottom-left `y = 74%-78%`, 36 px.

FFmpeg stacked layout from two 16:9 sources:

```bash
ffmpeg -i host.mp4 -i guest.mp4 -filter_complex \
"[0:v]scale=1080:810:force_original_aspect_ratio=increase,crop=1080:810[a];\
 [1:v]scale=1080:810:force_original_aspect_ratio=increase,crop=1080:810[b];\
 [a][b]vstack,pad=1080:1920:0:150:color=0x0B0B0D" -c:a aac clip.mp4
```

## 5. Audio for Podcast Clips

- Normalize voices to -16 LUFS and apply 2:1 compression, 80 Hz high-pass, 4-6 kHz presence +1.5 dB.
- Duck music bed to -30 LUFS under speech; no music under the hook's first 2s if the voice carries it.
- Remove room reverb count: if RT60 > 0.6s, apply a short de-reverb pass before compression.
- Master clip: **-14 LUFS integrated, -1 dBTP**.
- Cut both ends with a 20-40 ms fade so no clicks.

## 6. Captions and Text

- Burn word-level captions in 2-4 word chunks, `y = 62%-70%`, 56-72 px bold, highlight 1 power word in `#E5B94C`.
- Speaker labels: only show the name of the speaker when it is the first line of a new turn; auto-switch colors per speaker (host white, guest cream).
- Check proper nouns (names, brands) against the transcript; captions mis-spelled read as careless.

## 7. Sourcing and Release Checklist

1. Candidate log with 5 criteria scores saved per clip.
2. Clip hook <= 12 words; no clip starts with "yeah", "so", "well".
3. Clip self-contained: no reference to "earlier we discussed".
4. All speakers' names/labels correct.
5. Aspect ratio 1080x1920 30/60 fps; audio -14 LUFS / -1 dBTP.
6. Captions safe from bottom 20% and right 15%.
7. Thumbnails for 3 clip covers pulled from the peak emotional frame.

## 8. Anti-Patterns

- Picking the funniest 10-second moment with no setup - reads as nonsense without context.
- Long intros ("this is from episode 142 with...").
- Full 16:9 clip letterboxed in a vertical frame (90% of the screen is black).
- Splitting screen 50/50 when one speaker is silent 80% of the time.
- Clipping over uncomfortable swearing without bleeping when the account needs advertiser-safe content.
- Using a single static crop for a 60s clip with two speakers.
