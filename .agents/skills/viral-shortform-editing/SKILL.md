---
name: viral-shortform-editing
description: >-
  Edits modern, high-retention vertical short-form videos (TikTok, Instagram Reels,
  YouTube Shorts) using Python and FFmpeg. Use when asked to cut, caption, grade,
  add transitions, sound design, or viral meme timing to video clips.
  Don't use for static websites or plain text documents.
---
> **Global Taste Rule:** Always enforce root [AGENTS.md](../../../AGENTS.md) — anti-AI-slop, asymmetric human pacing, organic texture, zero template clichés.

# Viral Short-Form Video Editing Skill

Produce modern, crisp, TikTok/Reels-grade vertical videos (`1080x1920`, `30fps` or `60fps`).

## 1. Pacing & Retention Structure
- **0.0–1.5s Hook:** Start directly on the strongest visual/line — no slow fade-ins or dead air. Add a bold hook headline or quick punch-in zoom immediately.
- **Dynamic Rhythm:** Cut dead pauses tightly. Aim for a visual pattern interrupt every **2.0–3.5 seconds** (punch zoom `1.00 -> 1.10`, crop shift, angle jump, b-roll overlay, or clean motion graphic).
- **Avoid Over-Editing:** Match energy to the reference style. Clean talking-head / UGC edits need restrained overlays and faithful layout; fast gaming/comedy/Phonk edits need sharper cuts, kinetic text, and punchier SFX.

## 2. Transitions & Visual Effects
- Prefer clean, modern transitions: whip-zooms, 2–3 frame exposure flashes, subtle RGB/chromatic splits on hard beats, smooth speed-ramps, and directional slide cuts.
- Apply cohesive color grading (rich contrast, clean skin tones, subtle vignette, gentle film grain/halftone when fitting the mood).
- Keep all UI overlays and callout cards modern and minimal (dark translucent obsidian glass, sharp rounded corners, crisp stroke, zero crude default clipart).

## 3. Kinetic Captions & Typography
- Place subtitles in the **safe center-lower third** (`y ~ 62%–72%`), avoiding TikTok/Reels UI buttons on the right and caption bar at the bottom.
- Use bold, high-contrast sans-serif fonts (for English: `Anton`, `Montserrat ExtraBold`, or `Inter Black`; for Persian: `Vazirmatn Bold`).
- Highlight 1–2 power words per line in an accent color (`#E5B94C` gold, `#FFE600` yellow, or `#00E5FF` cyan) with crisp drop shadow/outline.
- Show **2–4 words per beat** synced tightly to speech rhythm.

## 4. Viral Meme & Audio Craft
- Use **context-matched** meme sound effects and visual gags only during real punchlines, awkward pauses, fails, or shock lines — never drown spoken dialogue.
- Layer subtle whooshes on transitions, light risers before drops, and crisp impacts on text slams.
- Duck background music under voice (`-14` to `-20 dB` below dialogue) so speech is crystal clear.
- **Master Loudness:** Normalize final audio to **`-14.0 LUFS`** integrated with true peak **`<= -1.0 dBTP`**.

## 5. Source & Legal Rules
- Use only user-supplied footage, original synthesized audio, or verified royalty-free sources (e.g., Pixabay/Pexels). If a sandbox blocks downloads, report it honestly rather than inserting broken links or copyrighted movies.

## 6. Export & Mandatory QA Checklist
1. Export as `H.264` (`libx264`), `yuv420p`, `AAC 48kHz 192kbps`, `-movflags +faststart` for instant mobile playback.
2. Verify exact duration, resolution, FPS, and zero decode errors via `ffprobe` / `ffmpeg`.
3. Confirm final loudness with `ffmpeg -af ebur128` / `loudnorm`.
4. Generate a labeled multi-frame **contact sheet JPG** across key timestamps (hook, transitions, captions, ending) and inspect it visually for black frames, clipped text, aspect distortion, or desync before delivering.
