---
name: srt-ass-karaoke-styling
description: Converts and styles SRT subtitles into ASS for FFmpeg/libass burn-in - karaoke word-by-word highlight (\k, \kf), positioned captions, per-word color, outline/box styles, fade and pop effects, and font/layout best practices for 1080x1920 and 1920x1080.
---

# SRT / ASS Karaoke Styling

SRT is **timing + text**; ASS adds **style + position + per-word animation**. Burn in with libass: `-vf "ass=subs.ass"` (or `subtitles=subs.ass`). Everything you want visually goes in the script header styles and inline override tags.

## 1. SRT -> ASS Conversion

```bash
ffmpeg -i in.srt out.ass          # basic convert (keeps default style)
# Or use a Python converter to control style/header:
```
libass `force_style` can override for simple styling without editing the ASS:
```bash
ffmpeg -i video.mp4 -vf "subtitles=in.srt:force_style='FontName=Vazirmatn,FontSize=58,Bold=1,PrimaryColour=&H00F4EBDD,OutlineColour=&H00000000,BorderStyle=3,Outline=2,Shadow=0,Alignment=2,MarginV=180'" -c:a copy out.mp4
```
- ASS colors are `&HAABBGGRR` (alpha, blue, green, red) — reversed from hex RGB.
- `BorderStyle=3` = opaque box; `1` = outline + shadow; `2` not valid for libass? (use 1 or 3).

## 2. ASS Header + Style for 1080x1920

```
[Script Info]
ScriptType: v4.00+
PlayResX: 1080
PlayResY: 1920
WrapStyle: 0
ScaledBorderAndShadow: yes
YCbCr Matrix: TV.709

[V4+ Styles]
Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, OutlineColour, BackColour, Bold, Italic, Underline, StrikeOut, ScaleX, ScaleY, Spacing, Angle, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding
Style: Default,Vazirmatn,64,&H00F4EBDD,&H00E5B94C,&H00000000,&H80000000,-1,0,0,0,100,100,0,0,1,5,0,2,60,60,380,1
Style: Box,Vazirmatn,60,&H00FFFFFF,&H00E5B94C,&H00000000,&HCC0B0B0D,-1,0,0,0,100,100,0,0,3,10,0,2,60,60,380,1
```
- `PlayResX/Y` must match the video resolution exactly or sizing is off.
- `Alignment=2` bottom-center (ASS numpad: 1-3 bottom, 4-6 middle, 7-9 top); `MarginV=380` on 1920 tall keeps the caption at ~y 1500, above the platform UI.
- Font size in ASS is **device pixels at PlayRes**; 60-72 px on 1080x1920 is the readable range.
- `SecondaryColour` is the karaoke pre-highlight color; `PrimaryColour` is the after-highlight color (or vice versa depending on your expectation).

## 3. Karaoke Timing (\k tags)

```
Dialogue: 0,0:00:01.20,0:00:03.10,Default,,0,0,0,,{\k45}This {\k20}is {\k38}how {\k52}it {\k30}works
```
- `\k<cs>` = duration in **centiseconds** (1/100 s) per word, reveal without fill.
- `\kf<cs>` = karaoke fill (sweep) across the word duration (best for singing/speaking highlight).
- `\ko<cs>` = outline highlight.
- Each word's `\k` value is its spoken duration; the tags fill the line's start..end time sequentially, so the sum must equal (end - start) in cs (or less - remainder is silence).
- `\K` (capital) = `\kf` with animation but fill only while active? In libass, `\K` is `\kf` without trailing fill reset in some renderers - stick to `\kf`.

One dialogue line per **phrase**, words split with `\kf` tags:
```
Dialogue: 0,0:00:12.00,0:00:15.40,Default,,0,0,0,,{\kf60}می‌خوای {\kf45}بدونی {\kf80}چطور {\kf55}انجامش {\kf60}بدیم؟
```

Auto-generate from word timestamps (Whisper/JSON): for each word, `cs = round((word.end - word.start)*100)`; set phrase start = first word start, `\k` = cs, and adjust the last word so the sum matches the visible window.

## 4. Word-Level Highlight Without \k (random access)

For a **single highlighted word** per phrase (power-word style), split into separate `Dialogue` events or use override tags with `\t`:
```
Dialogue: 0,0:00:05.00,0:00:07.20,Default,,0,0,0,,{\c&H4CB9E5&\b1}هرگز\N{\c&HF4EBDD&\b0}این کار را نکن
```
- Inline `\c&HBBGGRR&` changes the color from that point on; reset after the word.
- Use `\alpha&HFF&` for fade-out and `\t(0,150,\fscx112\fscy112)` for a pop.

## 5. Animation Tags That Work in libass

| Tag | Effect | Example |
| --- | --- | --- |
| `\fad(in,out)` | fade in/out ms | `{\fad(120,120)}` |
| `\fscx` / `\fscy` | horizontal/vertical scale | `{\fscx110\fscy110}` |
| `\t(ms,ms,\tag)` | animate over time | `{\t(0,150,\fscx105\fscy105)}` |
| `\move(x1,y1,x2,y2)` | move | `{\move(540,1500,540,1480)}` |
| `\pos(x,y)` | fixed position (overrides alignment margins) | `{\pos(540,1480)}` |
| `\an2` | numpad alignment per line | `{\an2}` |
| `\blur0.6` | soft glow | `{\blur0.6}` |
| `\bord5\shad0` | outline/shadow | `{\bord5\shad0}` |
| `\4c&H000000&` | shadow color | - |

Note: libass does not support `\p` drawings or `\clip` fully in all builds; test `\clip` before relying on it.

## 6. Layout Rules (1080x1920)

- Max 2 lines, 2-4 words per phrase (for karaoke), 1-2 lines for regular captions.
- Bottom-center at `\pos(540,1480)` or `MarginV=380`; never below y 1600 (platform UI).
- Outline 4-6 px, shadow 0-2 px; contrast: `#F4EBDD` on `#000000` outline or an opaque box.
- Accent color `#E5B94C` for the currently-spoken word (karaoke fill), `#F4EBDD` for the rest.
- Font: Vazirmatn (Persian), Inter/Anton (Latin); use `Bold=-1`.

## 7. Anti-Patterns

- `PlayResX/Y` left at 384x288 defaults (tiny subtitles on 1080p).
- `\k` durations not summing to the line duration (words hang or rush).
- `\k` values too short (< 15 cs) - unreadable flicker; merge short words.
- Burning captions with `subtitles=` while also uploading an SRT (double captions).
- 3+ lines per caption or 8+ words per line.
- Colors in hex without the `&H` order (BBGGRR) - wrong colors.
- Shadow larger than the outline (muddy text).
- Using karaoke fill on a line with no timing data (spreads evenly - inaccurate).

## 8. QA Checklist

1. `PlayResX/PlayResY` == video resolution.
2. `ffmpeg -vf "ass=file.ass"` burn succeeds (libass available in the build).
3. Word timings sum correctly; no word flashes < 150 ms.
4. Captions inside the safe zone (not under app UI) at 1080x1920.
5. Font installed on the render machine (libass silently falls back otherwise) - confirm with a test frame.
6. Colors in `&HAABBGGRR`; accent only on the active word.
7. Check 3 frames: first word, mid-phrase, last word.
8. Contrast on the brightest background frame >= 4.5:1.
