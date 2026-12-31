---
name: hook-first-3-seconds
description: Designs and edits the opening 0-3 seconds of a short-form video (Reels/TikTok/Shorts) so the viewer stops scrolling - triple hook (visual + spoken + on-screen text), frame-accurate timing tables, punch-in and pattern-interrupt recipes, hook A/B variants. Use when a video starts slow or retention drops in the first 3 seconds.
---
> **Global Taste Rule:** Always enforce root [AGENTS.md](../../../AGENTS.md) — anti-AI-slop, asymmetric human pacing, organic texture, zero template clichés.

# Hook-First 3 Seconds

The first 3 seconds decide 70-85% of a short's watch time. Build them as a **triple hook**:
one **visual** change, one **spoken** promise/shock, one **text** anchor — all in the same 0.0-1.2s window.

## 1. Hook Archetypes (pick ONE, never mix two)

| Archetype | Opening line pattern | Opening visual | Best niche |
| --- | --- | --- | --- |
| Result-first | "This is what X looks like after Y" | Show the end result, then rewind | transformation, fitness, design |
| Pattern-break | "Stop doing X — do this instead" | Contradicting B-roll or a red X over the old way | tutorials, tools |
| Curiosity gap | "Nobody tells you this about X" | Extreme close-up or obscured object | story, finance, tech |
| Stakes / loss | "You're losing $N every month doing X" | Number overlay slams in at frame 6-12 | business, productivity |
| Direct callout | "If you're a [audience], watch this" | Eye contact, face fills 60% of frame | coaching, UGC |

## 2. Frame-Accurate Timing Table (30 fps, 1080x1920)

| Time | Visual | Audio | Text |
| --- | --- | --- | --- |
| 0.00-0.20s | Strongest frame already on screen (no fade/logo) | Speech starts on frame 1 | Hook text already visible |
| 0.20-0.60s | Punch-in 1.00 -> 1.12 on the key word | First stressed word + subtle whoosh | Keyword in accent color |
| 0.60-1.20s | B-roll cut or angle jump (J-cut into next line) | Speech continues, small riser | Second text card (max 4 words) |
| 1.20-2.00s | Return to face OR result proof shot | Beat drop / SFX accent | Optional underline swipe |
| 2.00-3.00s | Set up the payoff promise ("by the end you'll...") | Voice steady, music -18 dB under voice | Progress marker "1/3" if listicle |

## 3. Hook Text Spec (vertical)

- Max **4-6 words**, 1 line preferred, 2 lines max. Font size 64-96 px on a 1080-wide canvas.
- Position: top-center zone `y = 12%-22%` so it never fights the platform caption bar (`bottom 20%`).
- Contrast: white `#FFFFFF` or cream `#F4EBDD` text on a solid pill `#0B0B0D` at 78% opacity, or heavy 6 px black stroke + 12 px shadow. Gold accent `#E5B94C` for the one power word.
- Animate in with a 4-6 frame pop (`scale 0.86 -> 1.04 -> 1.00`) synced to the stressed syllable — never a typewriter for hooks.
- Persian hook text: Vazirmatn Black / ExtraBold, 56-72 px, line-height 1.05, right-to-left, and keep English words in a separate line.

## 4. Editing Recipes (FFmpeg)

Punch-in on the keyword at 0.2s, back out at 1.2s:

```bash
ffmpeg -i in.mp4 -vf "scale=iw*1.12:ih*1.12,zoompan=z='if(between(t,0.2,1.2),1.0,1/1.12)*1.12':x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':d=1:s=1080x1920:fps=30" -c:a copy out.mp4
```

Simpler: cut the first 1.2s as a separate clip, apply `scale=1214:2160,crop=1080:1920` on it (a clean 12% punch-in), and butt it against the rest with a 2-frame white flash (`fade=t=in:st=0:d=0.066:color=white`).

Remove dead air before the first syllable:

```bash
ffmpeg -i raw.mp4 -af "silenceremove=start_periods=1:start_threshold=-35dB:start_silence=0.03" -c:v copy hook_clean.mp4
```

## 5. Hook A/B Matrix

Cut 3 hook variants of the same body (same body, different 0-3s), export as `hook_A.mp4`, `hook_B.mp4`, `hook_C.mp4`.
Compare **3-second view rate** (views that pass 3s / plays) instead of total views.

| Variant | Change only | Healthy 3s hold |
| --- | --- | --- |
| A | Result-first line | >= 65% |
| B | Pattern-break line | >= 65% |
| C | Text-only static hook frame | >= 55% |

Kill any variant under 45% after 2,000 impressions; promote the winner into the template.

## 6. Anti-Patterns

- Logo stinger, "hey guys welcome back", fade-from-black, or any empty frame in 0-0.5s.
- Text that repeats the spoken line word-for-word (wastes a channel).
- Three text cards stacked at once on a phone screen.
- Hook promise that the body does not pay off by second 12-15 (causes swipe-away spike).
- Music louder than the voice in the first second.
- Starting mid-word after a trim; always leave 1-2 frames pre-roll so the first phoneme is intact.

## 7. Pre-Flight Checklist

1. Frame 1 is the single most interesting frame of the whole video.
2. Spoken hook <= 12 words and finishes before 2.5s.
3. One accent-colored keyword; text readable at 25% zoom thumbnail size.
4. A visual change (cut, punch-in, B-roll) inside the first 1.2s.
5. No text inside the bottom 20% or right 15% (platform UI).
6. Audio peaks <= -1 dBTP, voice at -14 LUFS integrated before the body mix.
7. Variant files exported and named for the A/B log.
