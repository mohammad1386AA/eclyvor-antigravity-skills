---
name: persian-arabic-rtl-subtitles
description: Produces correct Persian/Arabic RTL subtitles for video - libass/fribidi shaping, ZWNJ half-spaces, mixed Latin/numbers within RTL lines, punctuation mirroring, font choice (Vazirmatn), and layout rules for vertical and horizontal captions.
---

# Persian / Arabic RTL Subtitles

RTL subtitles break in predictable ways: **reversed punctuation, broken letter joins, numbers on the wrong side, and mixed English drifting**. Fix at the text/bidi level and verify with a rendered frame, not just the editor preview.

## 1. Fonts and Rendering Stack

- Use a font with full Arabic/Persian coverage: **Vazirmatn** (Persian), **Estedad**, **IRANSansX**, **Noto Sans Arabic**, **Sahel**. Install it on the render machine; libass falls back silently to DejaVu and breaks shaping.
- FFmpeg builds with libass + fribidi + harfbuzz shape Persian correctly. Check: `ffmpeg -version | grep -i libass` and `ffmpeg -filters | grep subtitles`.
- In ASS, mark the script direction: put Persian text in `Dialogue` lines and rely on libass's bidi; if your tool supports `[Script Info]`? ASS has no per-script direction field, but `Encoding: 1` (UTF-8) in the Style line and libass bidi (enabled by default) handles RTL paragraph direction when the first strong character is RTL.

## 2. Essential Text Hygiene

| Issue | Fix |
| --- | --- |
| Letters disconnected | ensure the string is real Persian Unicode (not Arabic presentation forms), and the font has Arabic coverage |
| "می خواهم" split with space instead of نیم‌فاصله | use ZWNJ `\u200C`: `می\u200Cخواهم` |
| Persian digits vs Latin digits | keep one system per line: Persian `۰۱۲۳۴۵۶۷۸۹` or Latin `0123456789`; don't mix in one number |
| English word inside Persian | put Latin in a separate line if > 1-2 words; a single short Latin word is OK inline (bidi handles it) |
| Brackets/quotes mirrored | use paired characters ( ) [ ] « »; if broken, wrap the segment with `\u202B` (RLM) / `\u202C` markers |
| "؟" in the middle of a line looks reversed | it's fine in RTL, but add `\u200F` (RLM) after if needed |
| Ending period at the wrong end | Persian uses "٫" for decimal and "،" for comma; use the Persian comma `،` |
| "ی" and "ک" Arabic forms | Persian ی `\u06CC` and ک `\u06A9`, not Arabic ي `\u064A` / ك `\u0643` |
| Lam-Alef ligature (لا) in Arabic | fonts shape it automatically; if an override tag splits it, re-shape |

```python
# quick normalizer for Persian subtitle text before writing ASS
import re, unicodedata
def fa(t: str) -> str:
    t = t.replace("ي", "ی").replace("ك", "ک")
    t = re.sub(r"[\u200B\u200E\u200F]", "", t)            # remove stray zero-width
    t = re.sub(r" +", " ", t).strip()
    # ZWNJ fixes for common prefixes/suffixes:
    t = re.sub(r"\bمی +", "می\u200C", t)
    t = re.sub(r"\bنمی +", "نمی\u200C", t)
    t = re.sub(r" +ها\b", "\u200Cها", t)
    t = re.sub(r" +تر\b", "\u200Cتر", t)
    return t
```
- Do not blanket-replace all spaces with ZWNJ; only the known prefix/suffix positions.

## 3. Numbers and Units

- Phone numbers, prices, dates inside RTL: keep Latin digits in one block, and wrap with LRM (`\u200E`) at the start/end of the numeric run to keep the delimiter on the correct side: `\u200E[country-code] [area] [number]\u200E` (e.g. wrap the whole phone string with `\u200E` before and after).
- Thousand separators: Persian uses `٬` (U+066C) or a thin space; Latin `1,000` is common in tech contexts - stay consistent.
- Percent: in Persian it's "۲۰٪" (after the number); don't let bidi put the percent at the line start.

## 4. ASS Style for Persian (1080x1920)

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
Style: FA,Vazirmatn,58,&H00F4EBDD,&H00E5B94C,&H00000000,&H80000000,-1,0,0,0,100,100,0,0,1,5,0,2,70,70,360,1
```
- Persian glyphs look smaller at the same point size: use 56-64 px where Latin would be 52-56.
- `Bold=-1` (Vazirmatn Bold/Black) reads well on video; avoid thin weights under 500.
- Line-height is handled by `WrapStyle=0` (smart wrap); keep 2 lines max.
- Bottom-safe placement: `MarginV=360-400` on a 1920-tall canvas (above the platform caption bar).

## 5. Mixed Persian-English Lines

- Best: **separate lines** - Persian phrase on line 1, the English term on line 2 (smaller/less bold).
- If inline, isolate: `{\c&H00E5B94C&}AI{\c&HF4EBDD&}` colors the Latin word, and libass bidi keeps it inside the RTL flow.
- Long English brand names in one RTL line can push the whole line: use `\an2` fixed position and a slightly wider `MarginL/MarginR`.

## 6. Verification (do not skip)

1. Render a test frame with the **longest** line and the **most mixed** line: `ffmpeg -ss 3 -i out.mp4 -frames:v 1 check.png` and view it.
2. Check: letters joined, ZWNJ visible as a small gap (not full space), numbers on the right side, quotes not mirrored, no tofu boxes (missing glyphs).
3. If you see boxes: the font is missing on the render machine -> install it or use `fontsdir` in the subtitles filter:
```bash
ffmpeg -i in.mp4 -vf "ass=subs.ass:fontsdir=./fonts" -c:a copy out.mp4
```
4. Check the final app preview too - dynamic font substitution on some mobile players can look different.

## 7. Anti-Patterns

- Writing subtitle text in Windows-1256/legacy encodings (mojibake).
- Using Arabic ي/ك instead of Persian ی/ک.
- Missing ZWNJ -> "می خواهم" reads careless to native speakers.
- Mixing Persian digits inside a Latin number ("۱۲3") .
- Adding a manual `RTL` space in the middle of words (renders as a gap).
- Line breaking inside a ZWNJ compound ("می‌" at the end of line 1 and "خواهم" on line 2) - use a non-breaking approach or rewrite shorter.
- Captions in the bottom 15% on a 1080x1920 export (UI overlap).
- Testing only in Photoshop with a different text engine than libass.

## 8. QA Checklist

1. Font installed on the render machine (or `fontsdir` supplied); no tofu boxes.
2. All Persian ی/ک corrected; ZWNJ in می‌/نمی‌/ها/تر as appropriate.
3. Latin words on separate lines where longer than 1-2 words.
4. Numbers/dates/percent consistent and not re-ordered by bidi.
5. Quotes/brackets not mirrored on the rendered frame.
6. PS: caption block sits above y=1560 on 1080x1920 (MarginV 360-400).
7. Longest-line frame and most-mixed frame reviewed at 100%.
8. If both SRT and burn-in are delivered, the SRT is UTF-8 with BOM-less encoding and RTL-safe punctuation.
