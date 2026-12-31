---
name: ffprobe-qc-audit-checklist
description: Automated technical QC for delivered video files using ffprobe and FFmpeg detectors - stream/codec/pix_fmt checks, duration/size, loudness (ebur128/loudnorm), black frames, freezes, silence, clipping, and a final pass/fail checklist. Use before sending a master to a client or platform.
---

# ffprobe QC Audit Checklist

Never deliver without **measuring**. `ffprobe` shows what a file *is*; FFmpeg filters (ebur128, blackdetect, freezedetect, silencedetect) show what it *does*. Run both, save the report next to the file.

## 1. File & Stream Inventory

```bash
ffprobe -v error -show_entries format=filename,format_name,duration,size,bit_rate:stream=index,codec_type,codec_name,profile,width,height,r_frame_rate,avg_frame_rate,pix_fmt,color_space,color_primaries,color_transfer,sample_rate,channels,bit_rate,nb_frames -of json out.mp4
```
Expected for a standard social master:
- `codec_name: h264`, `profile: High`, `pix_fmt: yuv420p`
- `width/height`: 1080x1920 (or the contracted canvas), `r_frame_rate: 30/1`
- `color_space: bt709`, `color_primaries: bt709`, `color_transfer: bt709`
- Audio: `aac`, `sample_rate: 48000`, `channels: 2`, `bit_rate ~ 192000-256000`
- `duration` matches the brief within +/- 0.1s; `size` is within expectations (a 30s 1080p at CRF 18 is ~20-60 MB).

One-liner summary:
```bash
ffprobe -v error -select_streams v:0 -show_entries stream=codec_name,width,height,r_frame_rate,pix_fmt -of default=nw=1 out.mp4
ffprobe -v error -show_entries format=duration,size,bit_rate -of default=nw=1 out.mp4
```

## 2. Loudness and Peak (EBU R128)

```bash
ffmpeg -hide_banner -i out.mp4 -af "ebur128=peak=true" -f null - 2>&1 | tail -24
```
Look for the Summary block:
- `I:` integrated LUFS -> target -14 (social), -16 (podcast), -23 (broadcast) ± 1 LU.
- `LRA:` loudness range -> typically 5-12 LU for speech content; higher = dynamic swings.
- `True peak:` -> must be <= **-1.0 dBTP** (social/YouTube) or -2 dBTP (broadcast).
- `Peak:` sample peak -> no clipping (0.0 dBFS).

Quick alternative: `ffmpeg -i out.mp4 -af loudnorm=print_format=json -f null - 2>&1 | tail -15`.

## 3. Content Detectors

```bash
# Black frames > 0.2s (probably unintended)
ffmpeg -hide_banner -i out.mp4 -vf "blackdetect=d=0.2:pix_th=0.10" -an -f null - 2>&1 | grep blackdetect

# Frozen video > 1s (stuck frame / encoder stall)
ffmpeg -hide_banner -i out.mp4 -vf "freezedetect=n=-60dB:d=1.0" -map 0:v -f null - 2>&1 | grep freeze

# Silence > 1s in audio
ffmpeg -hide_banner -i out.mp4 -af "silencedetect=noise=-50dB:d=1.0" -f null - 2>&1 | grep silence

# Scene changes (sanity for a montage: should be many)
ffmpeg -hide_banner -i out.mp4 -vf "select='gt(scene,0.4)',showinfo" -f null - 2>&1 | grep -c showinfo

# Clipping / audio waveform stats
ffmpeg -hide_banner -i out.mp4 -af "astats=metadata=1:reset=0" -f null - 2>&1 | grep -E "Peak level|RMS level|Number of Infs|Max difference" | head
```

| Detector | Healthy result | Flag if |
| --- | --- | --- |
| blackdetect | only intentional black (start/end, <= 0.3s) | mid-video black >= 0.5s |
| freezedetect | none | freeze >= 1s inside a moving shot |
| silencedetect (-50 dB, 1s) | only intentional pauses | dead audio mid-delivery |
| astats Peak level | <= 0 dBFS, no Infs | any clipping/inf |

## 4. Frame and Sync Checks

- Exact frame count: `ffprobe -v error -count_frames -select_streams v:0 -show_entries stream=nb_read_frames -of csv=p=0 out.mp4` (compare with `duration * fps`).
- CFR check: `r_frame_rate` == `avg_frame_rate` (e.g. `30/1` vs `30/1`). A mismatch means variable frame rate -> platform lip-sync risk.
- A/V sync: extract first/last frames and a clap frame: `ffmpeg -ss 10 -i out.mp4 -frames:v 1 f10.png` and the same audio waveform around that timestamp; check the clap lines up.
- Rotation metadata: `ffprobe -v error -select_streams v:0 -show_entries stream_side_data=rotation -of default=nw=1 out.mp4` -> should be absent/0 for a properly exported vertical.

## 5. Visual Spot Checks (manual, 5 minutes)

Generate a contact sheet and look at it:
```bash
ffmpeg -i out.mp4 -vf "fps=1/2,scale=270:-1,tile=5x4" -frames:v 1 contact.jpg
```
- Check: no black/placeholder frames, titles cut off, safe-zone violations, wrong aspect, color banding, missing subtitles.
- Check the first and last frame specifically (`-frames:v 1`).

## 6. Batch Audit Script (pass/fail table)

```python
import subprocess, json, sys, re
def probe(p):
    j = json.loads(subprocess.run(["ffprobe","-v","error","-show_entries",
        "format=duration,size,bit_rate:stream=codec_type,codec_name,width,height,r_frame_rate,pix_fmt,sample_rate,channels",
        "-of","json",p], capture_output=True, text=True).stdout)
    v = next(s for s in j["streams"] if s["codec_type"]=="video")
    a = next((s for s in j["streams"] if s["codec_type"]=="audio"), {})
    return v, a, float(j["format"]["duration"])
def loud(p):
    out = subprocess.run(["ffmpeg","-hide_banner","-i",p,"-af","ebur128=peak=true","-f","null","-"],
                         capture_output=True, text=True).stderr
    i = float(re.findall(r"I:\s+(-?[0-9.]+) LUFS", out)[-1])
    tp = float(re.findall(r"True peak:\s+Peak:\s+(-?[0-9.]+) dBFS", out)[-1])
    return i, tp
for p in sys.argv[1:]:
    v,a,d = probe(p); i,tp = loud(p)
    ok = (v["pix_fmt"]=="yuv420p" and v["codec_name"]=="h264" and a.get("codec_name")=="aac"
          and tp <= -0.99 and abs(i+14) <= 1.0)
    print(f"{'PASS' if ok else 'FAIL'} {p}  {v['width']}x{v['height']} {v['r_frame_rate']} {v['pix_fmt']}  "
          f"{a.get('codec_name','-')} {a.get('sample_rate','-')}Hz  I={i} LUFS  TP={tp} dBTP  dur={d:.1f}s")
```

## 7. Anti-Patterns

- Trusting the NLE's export summary without probing the file.
- Delivering a file that has `pix_fmt: yuv444p` or 10-bit to a platform (rejects/re-encodes badly).
- Missing audio stream entirely (mute video) - verify `codec_type: audio` exists.
- Not checking `color_space: bt709` (some pipelines leave `unknown`, causing washed-out uploads).
- Variable frame rate exports (`avg_frame_rate != r_frame_rate`).
- Ignoring a mid-video freezedetect hit (stuck frame in a render).
- Checking loudness on the project instead of the delivered file.
- Looking only at the first frame; the last frame often has a black/empty gap.

## 8. Final Pass/Fail Checklist

1. Codec H.264 High, yuv420p, bt709, 8-bit; fps CFR matches brief.
2. Resolution and aspect exactly as contracted; no rotation metadata.
3. Audio AAC 48 kHz stereo, present, loudness target ±1 LU, true peak <= -1 dBTP.
4. Duration within 0.1s of the target; frame count consistent.
5. No unintended black frames (> 0.5s) or freezes (> 1s).
6. No mid-video silence > 1s (unless intentional).
7. Contact sheet + first/last frame reviewed for safe zones and titles.
8. File size/bitrate reasonable; filename convention followed; report saved next to the file.
