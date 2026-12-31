---
name: ffmpeg-platform-export-presets
description: Copy-paste FFmpeg export presets per platform - Instagram Reels, TikTok, YouTube Shorts/1080p, X, LinkedIn, Telegram, Discord, plus bitrate ladders, CRF choices, audio loudness and thumbnail export. Use when delivering the same video to multiple platforms.
---

# FFmpeg Platform Export Presets

Every platform re-encodes your file. Give it a **high-quality master in the right frame size, fps, and loudness** so it survives the platform's own compression. Below are tested starting presets; always confirm the platform's current upload specs in its help center.

## 1. Master Settings (start every export from this)

- Video: H.264 (`libx264`), CRF 16-18, preset slow, `yuv420p`, `-profile:v high -level 4.2`, 2s GOP (`-g 60` at 30 fps) for platform-seeking.
- Audio: AAC 192-256 kbps, 48 kHz, stereo, loudness normalized (-14 LUFS social, -16 LUFS podcast, -14 YouTube).
- `-movflags +faststart` on every MP4.
- Frame rate: 30 (or 60 for gaming/sports); never mix.

## 2. Vertical Social (1080x1920)

```bash
# Instagram Reels / TikTok / Shorts — high quality master
ffmpeg -i master.mov -vf "scale=1080:1920:flags=lanczos,setsar=1" \
  -c:v libx264 -preset slow -crf 17 -pix_fmt yuv420p -profile:v high -level 4.2 -g 60 \
  -c:a aac -b:a 256k -ar 48000 -ac 2 \
  -af "loudnorm=I=-14:TP=-1.0:LRA=11" -movflags +faststart vertical_1080.mp4

# 60 fps variant (gaming/sports)
ffmpeg -i master.mov -vf "scale=1080:1920:flags=lanczos,setsar=1,fps=60" \
  -c:v libx264 -preset slow -crf 18 -pix_fmt yuv420p -g 120 -c:a aac -b:a 256k -movflags +faststart vertical_60fps.mp4
```

| Platform | Canvas | Max length | Target bitrate (1080p) | Notes |
| --- | --- | --- | --- | --- |
| Instagram Reels | 1080x1920 (9:16) | 90s (2024+ up to 3 min) | 8-12 Mbps | 4:5 (1080x1350) also allowed in feed; cover image selects separately |
| TikTok | 1080x1920 | 10 min (web upload) | 8-15 Mbps | 30/60 fps; avoid letterboxing |
| YouTube Shorts | 1080x1920 | 180s (3 min) | 10-15 Mbps | Also needs 16:9 for the channel; Shorts should have <= 1 min for best reach (classic) |
| Snapchat Spotlight | 1080x1920 | 60s | 8-12 Mbps | Strong compression |
| LinkedIn video | 1080x1920 or 1080x1080 | 10 min | 8-10 Mbps | 1:1/4:5 works well in feed |

## 3. YouTube 16:9 (1080p/4K)

```bash
# YouTube 1080p SDR
ffmpeg -i master.mov -vf "scale=1920:1080:flags=lanczos,setsar=1,fps=30" \
  -c:v libx264 -preset slow -crf 17 -pix_fmt yuv420p -profile:v high -level 4.2 -g 60 \
  -c:a aac -b:a 256k -ar 48000 -af "loudnorm=I=-14:TP=-1.0:LRA=11" -movflags +faststart youtube_1080p.mp4

# 4K (scale from a 4K source, not an upscale)
ffmpeg -i master_4k.mov -c:v libx264 -preset slow -crf 18 -pix_fmt yuv420p -profile:v high -level 5.1 -g 60 \
  -c:a aac -b:a 256k -movflags +faststart youtube_2160p.mp4
```
- YouTube recommended upload: H.264 8 Mbps (1080p SDR) to 35-45 Mbps (2160p); CRF 17 from a good master is fine.
- HDR: HLG/PQ 10-bit needs `-pix_fmt yuv420p10le -color_primaries bt2020 -color_trc arib-std-b67 -colorspace bt2020nc` (skip unless the master is HDR).

## 4. Feed Formats (1:1 and 4:5)

```bash
# Instagram feed 4:5
ffmpeg -i master.mov -vf "scale=1080:1350:force_original_aspect_ratio=increase,crop=1080:1350,setsar=1" \
  -c:v libx264 -preset slow -crf 17 -pix_fmt yuv420p -c:a aac -b:a 192k -af "loudnorm=I=-14:TP=-1.0" feed_4x5.mp4
```
- X/Twitter: 1920x1080 or 1280x720, H.264, `-maxrate 8M -bufsize 16M`, AAC 128-192k; under 2:20 recommended.
- Telegram/GIF: short clips can be H.264 `-movflags +faststart`; "GIFs" in Telegram are silent MP4s (no audio track), 480-720p is plenty: `-an -vf "scale=720:-2" -crf 24`.

## 5. Loudness Normalization (do it in the same command)

- Two-pass for accuracy:
```bash
ffmpeg -i in.mp4 -af loudnorm=I=-14:TP=-1.0:LRA=11:print_format=json -f null -   # read measured values
ffmpeg -i in.mp4 -af loudnorm=I=-14:TP=-1.0:LRA=11:measured_I=..:measured_TP=..:measured_LRA=..:measured_thresh=..:offset=..:linear=true -c:v copy out.mp4
```
- For a quick single pass, the one-liner in section 2 is acceptable; for music-heavy audio do two-pass.
- Targets: social -14 LUFS (TikTok tightens toward -13/-14), YouTube -14 LUFS, podcasts -16 LUFS, broadcast -23 LUFS (EBU R128).

## 6. Thumbnails and Stills

```bash
ffmpeg -ss 00:00:05 -i out.mp4 -frames:v 1 -q:v 2 cover.jpg                 # jpg from a time
ffmpeg -i out.mp4 -vf "select=eq(n\,90)" -frames:v 1 -q:v 2 frame_090.png    # exact frame
```

## 7. QA

- `ffprobe -v error -show_entries stream=codec_name,width,height,r_frame_rate,pix_fmt,bit_rate -show_entries format=duration,size -of json out.mp4`
- Check audio loudness: `ffmpeg -i out.mp4 -af ebur128=peak=true -f null - 2>&1 | tail -20`.
- Upload as a draft and view on the actual phone app (platform UI overlaps, compression).

## 8. Anti-Patterns

- Uploading a 4K file to a 1080p-limited platform (long upload, no benefit).
- 4:2:0 10-bit (`yuv420p10le`) or HEVC for platforms that re-encode to H.264 (color shifts in some players).
- Variable frame rate phone recordings exported without `-r 30` (lip-sync drift after platform transcode).
- Bitrate above 30 Mbps for 1080p (no gain, upload pain).
- Boosting audio peaks to 0 dB (platform loudness-normalizes down; loses dynamics).
- No `+faststart` (slow start on mobile networks).
- Wrong aspect ratio with black bars (platform fills/blurs; looks amateur).
- Forgetting to convert 29.97 to 30 (stutter on some platforms).
