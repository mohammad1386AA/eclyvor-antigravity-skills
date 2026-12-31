---
name: whisper-transcript-edit-workflow
description: Uses Whisper (CLI or faster-whisper) transcripts to drive video editing - word-level timestamps, SRT/ASS generation, text-based cut lists, silence removal by transcript, and caption styling. Covers model choice, forced language, VAD, and text cleanup.
---

# Whisper Transcript Edit Workflow

Transcript-first editing is **faster and safer than scrubbing**: Whisper gives word timestamps -> you edit text -> you generate cuts and captions from the text. Works for any spoken language, including Persian.

## 1. Install and Run

```bash
# openai-whisper (PyTorch)
pip install -U openai-whisper
whisper input.mp4 --model medium --language fa --word_timestamps True \
  --output_format json --output_dir ./transcript --fp16 False

# faster-whisper (2-4x faster, lower VRAM)
pip install faster-whisper
python -c "
from faster_whisper import WhisperModel
m = WhisperModel('medium', device='cpu', compute_type='int8')
segs, info = m.transcribe('input.mp4', language='fa', word_timestamps=True, vad_filter=True)
import json
out = [{'start': s.start, 'end': s.end, 'text': s.text, 'words': [{'w': w.word, 's': w.start, 'e': w.end} for w in s.words]} for s in segs]
json.dump(out, open('transcript.json','w'), ensure_ascii=False, indent=1)
print(info.language, info.duration)
"
```

| Model | Speed (CPU) | Quality | Use |
| --- | --- | --- | --- |
| tiny / base | seconds | rough | rough timing drafts |
| small | quick | decent | English, clear audio |
| medium | moderate | good | default for most languages |
| large-v3 | slow (GPU recommended) | best | accents, Persian, noisy audio |

- Always set `--language` explicitly (auto-detect mislabels short clips and Persian/Urdu/Arabic).
- `--word_timestamps True` is essential for karaoke/cut lists.
- `vad_filter=True` (faster-whisper) drops music/silence hallucinations.
- GPU: `--fp16 True`; CPU: `--fp16 False` (avoids a warning).
- Subtitles: `--output_format srt` writes `input.srt` directly; tune `--max_line_width 42 --max_line_count 2`.

## 2. Text-Based Cut List

1. Open `transcript.json`, find repeats/fillers/tangents by text.
2. For each cut, record `[start, end]` (snap to word boundaries).
3. Build segments (kept ranges) and generate a filtergraph (see `ffmpeg-auto-silence-remover` section 3 for the concat pattern).

```python
import json
words = [w for seg in json.load(open("transcript.json")) for w in seg["words"]]
# find repeated sentences: any word sequence repeated within 5s -> keep the last take
def find_repeats(words):
    seen, cuts = {}, []
    for i in range(len(words)):
        key = " ".join(w["w"].strip().lower() for w in words[i:i+5])
        if key in seen and words[i]["s"] - seen[key] < 5.0:
            cuts.append((seen[key], words[i]["s"]))
        seen[key] = words[i]["s"]
    return cuts
print(find_repeats(words))
```
- Snap cut points 40-80 ms before/after the word boundary to avoid clipping phonemes.
- Use the word timestamps to also generate jump-cut positions for a fast talking-head edit.

## 3. Word-Timestamp -> ASS Karaoke

```python
import json
def cs(sec): return max(1, round(sec * 100))
def ass_from_words(segs, out="subs.ass", resx=1080, resy=1920, font="Vazirmatn", size=60):
    hdr = f"""[Script Info]\nScriptType: v4.00+\nPlayResX: {resx}\nPlayResY: {resy}\nWrapStyle: 0\nScaledBorderAndShadow: yes\n\n
[V4+ Styles]\nFormat: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, OutlineColour, BackColour, Bold, Italic, Underline, StrikeOut, ScaleX, ScaleY, Spacing, Angle, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding\n
Style: Default,{font},{size},&H00F4EBDD,&H00E5B94C,&H00000000,&H80000000,-1,0,0,0,100,100,0,0,1,5,0,2,70,70,360,1\n\n[Events]\nFormat: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text\n"""
    def ts(t):
        h=int(t//3600); m=int(t%3600//60); s=t%60
        return f"{h}:{m:02d}:{s:05.2f}"
    lines=[]
    for seg in segs:
        ws=seg["words"]
        if not ws: continue
        parts=[]; 
        for i,w in enumerate(ws):
            dur = cs(w["e"]) - (cs(ws[i-1]["e"]) if i else cs(seg["start"]))
            dur = max(dur, 12)
            parts.append(f"{{\\kf{dur}}}{w['w'].strip()}")
        text=" ".join(parts).replace("} ", "}{\\k0} ")   # optional spacing
        lines.append(f"Dialogue: 0,{ts(seg['start'])},{ts(seg['end'])},Default,,0,0,0,,{text}")
    open(out,"w",encoding="utf-8").write(hdr+"\n".join(lines)+"\n")
```
- Sum of `\kf` values should equal the phrase duration in cs; clamp each word >= 12 cs (0.12s).
- For Persian, apply the normalization from `persian-arabic-rtl-subtitles` before writing.

## 4. Text Cleanup Rules (post-Whisper)

- Names/brands: compare against a `names.txt` glossary and fix (`AutoHotkey` -> `AutoHotkey`, `Kubernetes` etc.).
- Numbers: Whisper writes digits or words inconsistently - normalize per caption style ("twenty" -> "20" for stats, keep words in prose).
- Punctuation: Whisper adds `...` and wrong commas; tidy per caption chunk.
- Persian: fix ي/ك -> ی/ک, add ZWNJ; check that `\u200c` survived export.
- Hallucination guard: Whisper invents text on silence/music ("Thank you for watching", "اشتراک‌گذاری کنید"). Drop segments whose `no_speech_prob > 0.6` or whose words fall in detected silence.

## 5. Caption Styling Output

- SRT from Whisper: `--output_format srt --max_line_width 42 --max_line_count 2` (adjust width for CJK/Persian: ~32-36 chars).
- For burn-in: convert SRT -> ASS with the style spec (see `srt-ass-karaoke-styling`).
- Check 2-3 frames after burn (font installed! see `persian-arabic-rtl-subtitles`).

## 6. Anti-Patterns

- Auto language detection on short/noisy clips (wrong language -> garbage).
- Using `tiny` for final Persian captions (misread letters).
- Cutting exactly at Whisper word boundaries without padding (clicks/clipped phonemes).
- Trusting hallucinated segments during silence/music.
- Ignoring punctuation (readability drops 30%).
- Word timestamps averaged evenly within a sentence instead of using `word_timestamps True`.
- Running on the final graded video with a loud music bed (transcribe from a dialogue-only stem if available).

## 7. QA Checklist

1. `--language` set explicitly; model adequate (medium+ for accented/Persian).
2. `word_timestamps True`; JSON contains `words[]` per segment.
3. Hallucinations dropped (no_speech_prob, silence overlap).
4. Names/numbers normalized; Persian glyph/ZWNJ fixed.
5. Cut points padded 40-80 ms; no clipped phonemes.
6. ASS karaoke timing sums to line duration; min word 12 cs.
7. Burn-in test frame checked (font + RTL + safe zone).
8. SRT delivered as UTF-8; line width <= 42 (or 32-36 for Persian).
