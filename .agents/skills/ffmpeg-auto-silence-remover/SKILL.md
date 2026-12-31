---
name: ffmpeg-auto-silence-remover
description: Removes silences and dead air from recordings with FFmpeg - silenceremove one-pass, silencedetect + segment cut for precise control, tuning thresholds for speech vs room tone, and avoiding clipped phonemes. Use for talking-head rough cuts, podcasts and voiceovers.
---

# FFmpeg Auto Silence Remover

Two tools with different jobs: **`silencedetect`** (find silences, no change) and **`silenceremove`** (cut them). `silenceremove` is fast but can clip word edges; use `silencedetect` + segment cutting when quality matters.

## 1. Detect First (always)

```bash
ffmpeg -i voice.mp4 -af "silencedetect=noise=-35dB:d=0.35" -f null - 2>&1 | grep -E "silence_(start|end)"
```
- `noise=-35dB`: the threshold below which audio counts as silence. Speech recordings: -30 to -38 dB. Noisy rooms: -25 to -30 dB.
- `d=0.35`: minimum silence duration to report (keep 0.3-0.5s so natural pauses survive).
- Output lines: `silence_start: 1.234` and `silence_end: 2.567 | silence_duration: 1.333`.

## 2. Quick Trim With silenceremove

```bash
# Remove silence at the start (dead air before the first word)
ffmpeg -i voice.mp4 -af "silenceremove=start_periods=1:start_threshold=-35dB:start_silence=0.05" -c:v copy head_trim.mp4

# Remove all silences longer than 0.4s mid-track (keeps 0.12s of padding)
ffmpeg -i voice.mp4 -af "silenceremove=stop_periods=-1:stop_duration=0.4:stop_threshold=-35dB:stop_silence=0.12" -c:v copy tight.mp4
```
- `stop_periods=-1` = remove all detected silences (negative means across the whole file, not just at the start).
- `stop_silence=0.12` keeps 120 ms of the silence (breathing room).
- `detection=peak` (default) vs `rms`? FFmpeg `silenceremove` uses `detection` = `rms`|`peak` in newer builds; RMS is more forgiving of transients. Or use `window` (default 0.02s).

## 3. Precise Cut (silencedetect + segments)

1. Parse the detect output into kept segments: for each `silence_start`/`silence_end`, keep `[prev_end, silence_start + pad]` and `[silence_end - pad, ...]` where `pad = 0.06-0.12s`.
2. Build a filtergraph that trims each kept range and concatenates.

```python
import subprocess, re, json
inp = "voice.mp4"; thresh = -35; min_d = 0.35; pad = 0.08
out = subprocess.run(["ffmpeg","-i",inp,"-af",f"silencedetect=noise={thresh}dB:d={min_d}","-f","null","-"],
                     capture_output=True, text=True).stderr
starts = [float(m) for m in re.findall(r"silence_start: ([0-9.]+)", out)]
ends   = [float(m) for m in re.findall(r"silence_end: ([0-9.]+)", out)]
dur = float(re.search(r"Duration: (\d+):(\d+):([0-9.]+)", out).group(1))*3600 + \
      float(re.search(r"Duration: (\d+):(\d+):([0-9.]+)", out).group(2))*60 + \
      float(re.search(r"Duration: (\d+):(\d+):([0-9.]+)", out).group(3))
keep, cur = [], 0.0
for s, e in zip(starts, ends):
    if s - cur > 0.05: keep.append((cur, min(s + pad, dur)))
    cur = max(cur, e - pad)
if dur - cur > 0.05: keep.append((cur, dur))
parts, labels = [], []
for i,(a,b) in enumerate(keep):
    parts.append(f"[0:v]trim={a}:{b},setpts=PTS-STARTPTS[v{i}];[0:a]atrim={a}:{b},asetpts=PTS-STARTPTS[a{i}]")
    labels.append(f"[v{i}][a{i}]")
graph = ";".join(parts) + ";" + "".join(labels) + f"concat=n={len(keep)}:v=1:a=1[v][a]"
open("filter.txt","w").write(graph)
subprocess.run(["ffmpeg","-i",inp,"-filter_complex_script","filter.txt","-map","[v]","-map","[a]",
                "-c:v","libx264","-crf","18","-c:a","aac","-b:a","192k","tight.mp4"], check=True)
```
- Pad both sides (0.06-0.12s) so word attacks and tails are not clipped.
- Add a 10 ms audio crossfade at each join (`acrossfade` or a short `afade`) or you'll hear clicks.
- Keep a room-tone track underneath: duplicate a 1s clean room-tone segment, loop it at -40 dB under the cut audio to hide the digital silence.

## 4. Threshold Tuning Table

| Recording | `noise` threshold | `d` min | Notes |
| --- | --- | --- | --- |
| Clean studio VO | -38 to -35 dB | 0.35-0.45s | Can be aggressive |
| Home room, some noise | -30 to -28 dB | 0.40s | Check for breath removal |
| Outdoor / traffic | -25 to -22 dB | 0.50s | Don't over-cut; use manual pass |
| Music bed present | not suitable | - | Use sidechain/duck first or manual cuts |

## 5. What Still Needs a Human Pass

- Repeated takes, "um" fillers, false starts are **not** silences; remove with a transcript-based workflow (see `whisper-transcript-edit-workflow`).
- Listen to the 2 seconds around every cut at 0.75x; clipped "s/t/p" consonants are the common failure.
- If total removed > 30% of the clip, the audio may now feel jumpy; add a subtle room tone / music bed.

## 6. Anti-Patterns

- `stop_silence=0` (zero padding) -> clipped words.
- Threshold -50 dB in a noisy room (nothing gets detected).
- Threshold -15 dB (cuts quiet speech).
- Applying `silenceremove` to music or a podcast with a music bed.
- Not adding room tone (cut points sound like the mic turned off).
- Using the same settings for every file (calibrate per recording).
- Removing all breaths (sounds robotic/TTS).

## 7. QA Checklist

1. `silencedetect` run first and thresholds noted.
2. Padding >= 0.06s on both sides of every cut.
3. Room tone bed under the final mix (-40 dB).
4. Listen to the joins at 0.75x: no clicks, no clipped consonants.
5. Breaths preserved where natural (at least 1 per sentence gap).
6. Total silence removed makes sense (not > 35% unless the source was mostly dead air).
7. Video length matches the new audio duration (frame-level trim or re-mux).
8. Final audio normalized to -16 LUFS (voice), -1 dBTP.
