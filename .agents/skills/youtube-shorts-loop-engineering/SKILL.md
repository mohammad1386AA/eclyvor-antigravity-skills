---
name: youtube-shorts-loop-engineering
description: Engineers seamless loop points for YouTube Shorts, Reels and TikTok - matching last frame to first frame, audio continuity, loop-bait lines, frame-level cut math at 30/60 fps, and how the Shorts player's swipe-in transition affects your first frame. Use when you want repeat views and higher average percentage viewed.
---

# YouTube Shorts Loop Engineering

YouTube counts a "view" on absorption, but **repeat views** happen when the last frame cuts invisibly to the first. A clean loop turns a 30s short into an effectively endless one and status "replayed" jumps.

## 1. The Loop Point Math

For a 30 fps timeline, total frames `N = seconds x 30`, this must be true:
`|frame(last)| ≈ |frame(first)|` on subject position, brightness, and motion vectors.

- Keep the final **8-12 frames** with near-zero subject motion or matching velocity to the first frames.
- Cut the last frame(s) until the motion direction matches: if frame 1 shows the subject entering left, the last frame must exit right or be still.
- If the loop line is repeated ("...and that's why I still do it"), the last 0.3s duplicate of the opening audio can be cut and replaced by a 2-4 frame audio crossfade.

## 2. Two Loop Types

| Type | How | When |
| --- | --- | --- |
| Seamless visual loop | Last frame == first frame; action completes a circle | Satisfying visual, transitions, POV, "weirdly satisfying" |
| Narrative loop | Last line references the first line ("...which is exactly why you do X") | Talking head, listicle, story (a small jump is acceptable if the thought closes) |

Seamless requires BOTH visual match AND audio that doesn't have a start-of-track attack click. Add a 5 ms fade-in on frame 0 and 5 ms fade-out on the last frame.

## 3. Loop-Bait Line Formulas

- Open-loop: "Wait for the end." is weak. Use: "This happened 3 times before I noticed."
- Closer that reopens: end with the same question as the start.
- Cut on the reaction: cut out 0.3-0.5s **before** the end of the action, so when it restarts the viewer's brain completes it.
- Ask a second-question at the end that the loop starts to answer.

## 4. Frame-Level Recipe (FFmpeg)

Trim to exact frame count and loop-crossfade the audio:

```bash
# exact 30s loop at 30fps = 900 frames, audio 5ms fades
ffmpeg -i cut.mp4 -vf "trim=end_frame=900,setpts=PTS-STARTPTS" \
  -af "afade=t=in:st=0:d=0.005,afade=t=out:st=29.995:d=0.005" \
  -c:v libx264 -crf 16 -pix_fmt yuv420p -r 30 -c:a aac -b:a 192k loop.mp4
```

In a timeline: place the first frame over the last frame at 100% opacity for 1 frame to check the jump; use the difference view (blend mode "Difference", 100%) - a black frame means a perfect match.

## 5. The First 0.3s After Loop

- The Shorts player transitions with a swipe; viewers who replay see frame 1 immediately. So frame 1 must carry the strongest visual + text - not a fade from the end.
- Don't put a title card or a black frame at 0:00; the swipe would land on black.
- Text that flashes at the very start on loop: avoid full-frame white flashes on frame 0-2 at > 60% brightness; the replay flash is harsh on the eyes and causes swipe-away.

## 6. Audio Loop Discipline

- Music: cut on a loop-friendly point (end of a bar, or the start of a bar with the previous bar's tail faded). For 120 BPM, a loop length of 4 bars = 8s; use multiples for 24s/32s.
- If the music has a vocal, loop at a phrase boundary, not mid-word.
- Loopable ambience: crossfade the ambience bed's tail into its head with a 100-200 ms equal-power crossfade.
- Total loudness must still hit -14 LUFS integrated with -1 dBTP true peak, measured across the whole loop.

## 7. Measuring the Loop

| Metric | Weak | Good |
| --- | --- | --- |
| Average % viewed (30s short) | < 70% | > 100% |
| Replayed ("looped") status | no | yes in Shorts feed |
| Swipe-away in first 1s | > 30% | < 20% |

YouTube Studio Shorts shows "Viewed vs swiped away"; a looped short shows avg % viewed over 100%. Stack 2 loopable ideas in one short (A->B->A) to hold for 60s.

## 8. Anti-Patterns

- Adding a fade-to-black at the end ("outro") - physically breaks the loop.
- Outro card "follow for more" for 2s; kills loop and completion.
- Audio click at the seam from a hard cut in the waveform.
- Last frame subject center vs first frame subject left (jump visible in replay).
- Music that resolves (final chord) at the end - loop sounds wrong; cut before resolution.
- Wrapping a 30s clip in a 12s intro.

## 9. QA Checklist

1. Difference view of frame 1 vs last frame shows near-black.
2. Audio seam has zero click; check waveform at 0 and at the end.
3. No fade to black, no outro card.
4. Loop line closes the narrative if the visual can't be seamless.
5. Loop length matches a musical phrase boundary.
6. -14 LUFS integrated over the full loop, -1 dBTP.
7. Played 3 times in a row without an audible/visible seam.
