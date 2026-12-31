---
name: app-demo-walkthrough-video
description: Records and edits clear app demo/walkthrough videos (onboarding, feature tour, tutorial) - device mockups, zoom choreography, step numbering, cursor and tap highlights, captions and pacing rules. Use for App Store previews, help-center videos and feature tutorials.
---

# App Demo Walkthrough Video

A walkthrough teaches **one task to completion**. The viewer must always see where the tap happens and what changed. Cut ruthlessly: no loading spinners, no login, no irrelevant screens.

## 1. Script First: Task -> Steps -> Screens

Write the step list before recording:

| Step | Screen | Action | On-screen result |
| --- | --- | --- | --- |
| 1 | Home | Tap "+ New project" | Empty project opens |
| 2 | Project | Type name, tap Create | Project card appears |
| 3 | Editor | Tap "Add media" -> pick | Media thumbnails show |
| 4 | Editor | Tap Export | Progress -> success toast |
| 5 | Success | Show the final file | Done |

One video = one task. Keep to 5-8 steps and 30-75s. If a flow needs more than 8 steps, split into parts.

## 2. Recording Specs

- **Phone**: record with the OS screen recorder at native resolution (e.g. 1290x2796 @ 60 fps), do-not-disturb on, battery full, dark mode consistent with your brand.
- **Web**: 2560x1440 @ 60 fps; browser zoom 125%; hide bookmarks, clean user profile, no extensions icons.
- **Device frames**: iPhone frame PNG (transparent bezel) on a solid/gradient background `#0B0D12`; a subtle drop shadow (y 40, blur 80, alpha .45); phone rotated 0° (don't tilt beyond 6°).
- **Horizontal walkthrough**: use a tablet/desktop frame or a cropped screen at 16:9 with a 2.5D angled view (rotateY 6-10°).

## 3. Zoom and Pan Choreography

- Start each step at 1.0 (full screen), zoom to 1.6-2.4 on the touched control over 0.4-0.6s (ease-out), hold 0.8-1.6s, then pan/zoom out for the next step.
- Never zoom during a tap; settle the zoom first, then show the tap.
- Pan using critical damping (no overshoot) and keep the target within the center third.
- Use a 6-8 frame crossfade or a 3-frame zoom blur between steps (no default dissolve).
- Zoom origin: set the anchor point on the target element, not the frame center.

## 4. Tap and Cursor Highlights

- Tap indicator: a circle 56-72 px at 30% accent with a 12 px expanding ring, 0.3-0.4s, synced to the tap frame.
- Cursor (web): 28-34 px, white fill + 2 px dark outline, click = 0.92 scale dip 2 frames.
- After a tap, highlight the **result** area with a 2-3 px accent ring + 12% fill for 0.8-1.2s.
- Dim the rest of the screen by 20-35% during a focus step (radial mask), never more than 3s at a time.

## 5. Step Numbering and Captions

- Step chip: "Step 2 of 5" top-left, 28-34 px, at y 6%-10%; vanish during the final success shot.
- Caption bar: bottom `y = 78%-86%` for horizontal; for vertical use `y = 70%-78%` (avoid platform UI).
- Action captions are imperatives: "Tap New project", "Name it", "Export".
- Highlight the verb by color or bold: **Tap** New project.
- Optional VO: 150-170 wpm, -16 LUFS; pause 0.3-0.5s between steps.

## 6. Pacing Rules

| Segment | Duration | Rule |
| --- | --- | --- |
| Intro (title card) | 1.5-3s | Title + one line, never a talking-head pre-roll |
| Per step | 3-8s | Zoom 0.5s + hold + action + result |
| Result confirm | 1.0-1.5s | Show the success state long enough to read |
| Outro | 2-4s | End state + CTA/next-step link |

Cut all loading/transition screens (speed them 400-800% or cut through). If loading > 1s, add a 3-frame flash to signal the skip.

## 7. Sound

- UI SFX: soft tap (0.05-0.1s), success chime (0.3-0.5s) only on completion.
- Music bed: minimal tech/lo-fi at -26 to -24 LUFS; duck -6 dB under VO.
- No music at all is fine for help-center videos - clarity beats vibe.
- Master: -14 LUFS integrated, -1 dBTP.

## 8. Accessibility and Help-Center Extras

- Deliver an **SRT** alongside (steps + narration); burn captions optional.
- Keep text contrast >= 4.5:1; font >= 28 px at 1080p for captions.
- Provide a still contact sheet of steps for docs.

## 9. Anti-Patterns

- Recording the login/signup flow (viewers bail).
- Cursor zooms that land off-target ("where did they tap?").
- Unlabeled taps on tiny icons at 1.0 zoom.
- Auto-scrolling recordings that move while the narrator speaks.
- Five minutes of clicking with no step counter.
- A phone screen without a frame on a white background (floats awkwardly), or a double-captioned video (platform auto-captions + burned).
- Show the OS status bar with 3% battery and a timer (looks careless); crop or mask it.

## 10. QA Checklist

1. One task, <= 8 steps, total 30-75s.
2. Every tap visible: cursor/tap ring + zoomed target.
3. Every step shows its result for >= 0.8s.
4. No loading spinners, no login, no debug UI.
5. Consistent device frame and background.
6. Captions safe from platform UI; step counter correct.
7. Audio: taps/chime clean; -14 LUFS, -1 dBTP; VO -16 LUFS.
8. SRT exported and matching the narration.
