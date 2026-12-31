---
name: ffmpeg-waveform-audiogram
description: Renders podcast audiograms and waveform visuals with FFmpeg - showwaves/showfreqs/showspectrum over artwork or video, vertical 1080x1920 and square layouts, color/gradient control, looped backgrounds and loudness. Use for podcast clips, music promos and audiogram reels.
---

# FFmpeg Waveform Audiogram

An audiogram = **audio visualization layer + artwork + title**. FFmpeg has three visualizers: `showwaves` (bars/line/p2p/cline), `showfreqs` (spectrum bars), `showspectrum` (spectrogram heatmap). Keep the visualizer inside the bottom third and the artwork dominant.

## 1. Vertical Audiogram (1080x1920, cover + waveform)

```bash
ffmpeg -loop 1 -i cover.jpg -i episode.mp3 -filter_complex \
"[0:v]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,boxblur=30:1,eq=brightness=-0.25[bg];\
 [0:v]scale=860:-1[art];\
 [1:a]showwaves=s=900x240:mode=cline:colors=0xE5B94C|0xF4EBDD:rate=30:scale=sqrt[wav];\
 [bg][art]overlay=(W-w)/2:260[tmp];\
 [tmp][wav]overlay=(W-w)/2:1180:shortest=1[out]" \
 -map "[out]" -map 1:a -c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p \
  -c:a aac -b:a 192k -af "loudnorm=I=-14:TP=-1.0:LRA=11" -shortest audiogram.mp4
```

- `showwaves=s=WxH:mode=cline|line|p2p|point|bars:colors=c1|c2:rate=30:scale=sqrt|lin|log`.
  - `cline` (centered line) is the modern podcast look; `bars` is the classic; `p2p` for dense energy.
- `rate=30` matters: match your video fps; higher rate (60) looks smoother.
- `scale=sqrt` gives loudness-independent dynamics (quiet parts still show); `lin` is literal amplitude.
- Background: blurred cover at -0.2 to -0.3 brightness, plus a dark gradient overlay for legibility.
- Artwork: 860 px wide in vertical, centered at y=260 with a 24 px radius mask? (rounded mask needs a shape; use `geq` or a PNG alpha frame if desired).

## 2. Square Audiogram (1080x1080)

```bash
ffmpeg -loop 1 -i cover.jpg -i audio.wav -filter_complex \
"[0:v]scale=1080:1080:force_original_aspect_ratio=increase,crop=1080:1080[art];\
 [1:a]showwaves=s=980x180:mode=cline:colors=0xE5B94C:rate=30:scale=sqrt[wav];\
 [art][wav]overlay=50:860:shortest=1[out]" \
 -map "[out]" -map 1:a -c:v libx264 -crf 18 -c:a aac -b:a 192k -shortest square.mp4
```

## 3. Spectrum Alternative (bars dance to the beat)

```bash
[1:a]showfreqs=s=900x260:mode=bar:colors=0xE5B94C|0xF4EBDD:win_size=2048:overlap=0.9:ascale=log:rate=30[wav]
```
- `ascale=log` spreads the frequency axis like a real EQ.
- `showspectrum=s=900x260:color=fiery|intensity|rainbow:scale=log:fscale=log:legend=0` gives a heatmap band; nice under a blurred artwork.

## 4. Layout Rules (vertical)

| Zone | y | Content |
| --- | --- | --- |
| Top UI | 0-170 | keep empty |
| Title | 200-320 | episode title, 56-72 px (drawtext) |
| Artwork | 380-1180 | cover 800x800 centered |
| Waveform | 1220-1400 | 900x180-220 |
| Caption/progress | 1450-1520 | optional episode number/timestamp |
| Platform UI | 1560-1920 | keep empty |

- Use `drawtext` for the title with `enable='between(t,0,4)'`, or burn the title onto the artwork ahead of time.
- Text color `#F4EBDD` on the dark blurred background (contrast >= 4.5:1).

## 5. Section Cut Audiogram (60-90s clip from a long audio)

- Trim audio: `-ss 125 -t 75 -i episode.mp3` (accurate with `-ss` after `-i`? Place `-ss` before `-i` for speed and `-t 75` after).
- Always fade audio in/out 0.3-0.5s and video: `afade=t=in:d=0.3,afade=t=out:st=74.5:d=0.5`.
- The waveform should start from silence at the trim point (padded 0.1s) so there's no jump.

## 6. Performance and Correctness

- `-loop 1` for a still image input + `-shortest` so the output ends with the audio.
- `showwaves` frame rate is set by `rate=30`; scale the graph to a fixed `s=WxH` (bigger = more CPU).
- Use PNG artwork with high resolution (>= 1400x1400) - JPEG artifacts get amplified by the blur.
- Keep the audio bitrate 192k AAC 48kHz; loudness normalized to -14 LUFS for social, -16 for podcast video.

## 7. Anti-Patterns

- Waveform covering the artwork or title.
- Full-frame rainbow spectrogram (looks like a screensaver).
- `scale=lin` with a quiet podcast (flat line) - use `sqrt` or compress the audio first.
- Waveform in neon colors that clash with the cover; keep one accent from the cover.
- JPEG cover photos (blur, shows blocks).
- Forgetting `-shortest` (output runs forever or cuts at the image loop's 2 frames).
- Text under the platform UI (bottom 20%).
- No fade at the start/end of a trimmed section (click).

## 8. QA Checklist

1. Waveform in the lower third, artwork visible and sharp (>= 800 px).
2. Accent color sampled from the cover; waveform not covering text.
3. `rate=30` matches the export fps.
4. Output length == audio length (`-shortest`); 0.3-0.5s fades in/out.
5. Audio -14 LUFS (social) / -16 LUFS (podcast video), -1 dBTP.
6. Title text >= 48 px and inside safe zone.
7. Loop: the audiogram is typically used as a video, not a loop - but the waveform's first/last frames shouldn't pop.
8. ffprobe confirms 1080x1920, yuv420p, AAC 48 kHz.
