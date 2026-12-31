---
name: retention-curve-editing
description: Diagnoses and repairs a short-form or YouTube retention curve - maps drop-off timestamps to concrete edit fixes (cut length, pattern interrupts, open loops, payoff timing), builds an edit-decision map from analytics, and sets realistic retention benchmarks. Use when viewers swipe away mid-video or YouTube Analytics shows a cliff.
---

# Retention-Curve Editing

Read the curve like an X-ray: every cliff is a specific edit defect at a specific second. Match the timestamp on the graph to the frame in the timeline before changing anything.

## 1. Benchmark Shape (vertical short, 30-60s)

| Timestamp | Healthy % viewers remaining | Typical failure signal |
| --- | --- | --- |
| 1s | 85-95% | < 75% = thumbnail/first frame problem |
| 3s | 65-80% | cliff at 1-3s = slow hook, dead air, weak text |
| 10s | 50-65% | cliff at 4-10s = promise unclear, setup too long |
| 25s | 40-55% | gradual slope = pacing too slow, no interrupts |
| 50s | 30-45% | cliff near end = no reason to stay for payoff |
| loop point | 5-15% replays | flat line at end = no loop hook |

For long-form (8-15 min YouTube): > 55% average view duration is good; > 70% is elite. Any cliff > 8% of viewers lost in one 5-second window deserves a fix.

## 2. Timestamp-to-Fix Table

| Symptom on the curve | Likely cause | Edit fix |
| --- | --- | --- |
| Vertical cliff at 2-4s | Hook over-promised / mismatch with first visuals | Rewrite first line to match the literal first frame; cut all pre-roll |
| Steady -3%/s decline | Talking-head with no visual change | Add a pattern interrupt (punch-in, B-roll, overlay) every 2.5-4s |
| Cliff at the start of an explanation | Dense jargon in first sentence | Insert a 1-line "why you care" bridge before the explanation |
| Cliff right before a story payoff | Payoff too late / too weak | Move payoff 20-30% earlier; cut 2-3 setup sentences |
| Cliff at 40-70% | Mid-section list item is filler | Delete that item entirely; renumber the list |
| Flat tail with low completion | No ending punch | Trim last 2-3s; add a loop cut back to frame 1 |
| Spike (rewatch) at 70-85% | A good visual or line - viewers replay it | Replicate that beat every 20-25s |

## 3. Open-Loop and Payoff Placement

- Plant **one open loop** in the first 5s ("the third one is why most edits fail") and pay it off by 75-85% of runtime.
- Plant **micro-loops** every 8-12s ("wait for the before clip") and close them within 5-8s.
- Never leave a loop unclosed - unclosed loops read as clickbait and tank repeat views.
- One main payoff per video. Two competing payoffs split attention and cut completion ~10-15%.

## 4. Pattern-Interrupt Cadence

Count visual changes per 10 seconds in your timeline. Target rates:

| Video type | Visual events / 10s | Examples |
| --- | --- | --- |
| Talking head (educational) | 4-6 | punch-in, caption emphasis, B-roll 1-2s, icon overlay |
| Listicle / explainer | 6-8 | number cards, zoom, slide, clip switch |
| Gaming / hype | 8-12 | speed ramp, shake, flash, crash zoom |
| Faceless doc | 3-5 | archival clip change, map zoom, text card |

A visual event is any change on screen a muted viewer would notice: crop change, cut, overlay appear, camera move, color pop. A pure caption word change does NOT count.

## 5. Workflow

1. Export the retention CSV from YouTube Studio -> Analytics -> Engagement -> Advanced mode; or read the Reels/TikTok per-second retention graph.
2. Note the 3 largest negative deltas; convert each timestamp into a frame number (`frame = seconds x fps`).
3. Open the timeline, find the exact frame, and label the defect in one of: hook, relevance, pacing, clarity, loop, payoff.
4. Apply only the matching fix from table 2. Log the change.
5. Re-post (or new variant) only after one change per variant so attribution stays clean.

Mini script to summarize a CSV of `elapsed_video_time_ratio, audience_watch_ratio`:

```python
import csv, sys
rows = [(float(r['elapsed_video_time_ratio']), float(r['audience_watch_ratio'])) for r in csv.DictReader(open(sys.argv[1]))]
deltas = sorted(((rows[i][1]-rows[i-1][1], rows[i][0]) for i in range(1, len(rows))), reverse=True)[:5]
for d, t in deltas: print(f"drop {abs(d)*100:.1f}% at {t*100:.1f}% of runtime")
```

## 6. Quick Structural Templates That Hold Retention

- **Problem -> proof -> fix -> payoff -> loop** in 35s: 0-3s hook, 3-8s problem, 8-18s proof, 18-28s fix, 28-32s payoff, 32-35s loop line.
- **Listicle of 3**: item 1 short (6s), item 2 medium (8s), item 3 longest (12s) - save your best for last.
- **Story arc in 45s**: inciting incident 0-4s, escalation 4-20s, turn 20-32s, resolution 32-40s, one-line lesson 40-45s.

## 7. Anti-Patterns

- Editing by feel against a flat analytics graph - always map to timestamps first.
- Adding more jump cuts to a hook problem (cuts do not fix relevance).
- "Fixing" the middle by adding music; sound does not repair a pacing hole.
- Re-checking retention before 500+ views - noise dominates small samples.
- Moving the payoff later hoping to "build tension" - viewers do not owe you patience.

## 8. QA Checklist

1. The 3 largest drops are timestamped and tied to an exact frame.
2. Every drop has a labeled cause from the 6 categories.
3. Open loops are listed with their close timestamp.
4. Visual event density meets the table for this format.
5. The final frame can hard-cut to frame 1 without a visible jump.
6. One change per variant; baseline saved for comparison.
