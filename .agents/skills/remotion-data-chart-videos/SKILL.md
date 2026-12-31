---
name: remotion-data-chart-videos
description: Builds animated charts and data videos in Remotion (React) - bar/line/donut/ranking bar-chart-race, count-up numbers, interpolation timing, axes formatting and export presets. Use for data explainers, stat reveals and report videos.
---

# Remotion Data Chart Videos

Animated charts work when **growth is eased, labels stay ahead of the motion, and every value is readable for at least 1.5s after settling**. Build a reusable `<AnimatedBar>` etc. with `spring({frame, fps, config:{damping:200}})` or `Easing.out(Easing.cubic)`.

## 1. Project Skeleton

```tsx
import { AbsoluteFill, useCurrentFrame, useVideoConfig, interpolate, spring, Easing } from "remotion";

const clamp = { extrapolateLeft: "clamp", extrapolateRight: "clamp" } as const;

export const Bar = ({ value, max, delay }: { value: number; max: number; delay: number }) => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();
  const p = spring({ frame: frame - delay, fps, config: { damping: 200, mass: 0.8, stiffness: 120 } });
  const w = (value / max) * p * 100;
  return (
    <div style={{ display: "flex", alignItems: "center", gap: 24, height: 72 }}>
      <div style={{ width: `${w}%`, height: 44, background: "#E5B94C", borderRadius: 8 }} />
      <span style={{ fontSize: 34, color: "#F4EBDD", fontVariantNumeric: "tabular-nums" }}>
        {Math.round(value * p).toLocaleString()}
      </span>
    </div>
  );
};
```

## 2. Chart Timing Defaults (30 fps)

| Element | Duration | Curve |
| --- | --- | --- |
| Chart card in | 12-16 frames | Easing.out(Easing.cubic) |
| Bars grow | 24-40 frames | spring damping 200 (no overshoot for data) |
| Bar stagger | 2-4 frames per bar | - |
| Numbers count up | same as bar growth | linear with bars |
| Line chart draw | 35-50 frames | Easing.inOut(Easing.cubic) via strokeDashoffset |
| Hold/settle | >= 45 frames (1.5s) | static |
| Exit | 10-14 frames | Easing.in(Easing.cubic) |

- Never let a spring bounce a value: set `damping: 200` (critically damped) for numbers; keep footer labels on the same frame grid.
- Use `interpolate(frame, [start, end], [0, 1], {...clamp, easing: Easing.out(Easing.cubic)})`.

## 3. Chart Types and Key Code Bits

**Line chart (SVG):**
```tsx
const len = pathLength; // compute from points
const dash = interpolate(frame, [0, 40], [len, 0], clamp);
<path d={d} fill="none" stroke="#E5B94C" strokeWidth={6} strokeDasharray={len} strokeDashoffset={dash} />
```
- Add a dot at the last point (interpolate its x/y along the points by progress).
- An area fill under the line fades in after the line (opacity 0 -> 0.25 over 8 frames).

**Donut:**
```tsx
const circumference = 2 * Math.PI * r;
const offset = circumference * (1 - p * (value / 100));
<circle r={r} cx={150} cy={150} fill="none" stroke="#E5B94C" strokeWidth={26}
  strokeDasharray={circumference} strokeDashoffset={offset} strokeLinecap="round"
  transform="rotate(-90 150 150)" />
```

**Ranking bar chart race:** sort data per frame, tween bar positions with `interpolate(frame, [f0, f1], [y0, y1])`; key the order array per date; use `spring` per bar only on value, position uses eased interpolation so bars don't jitter.

## 4. Axis and Label Rules

- Y-axis: 4-6 ticks max; abbreviate (1.2K, 3.4M); grid lines `rgba(255,255,255,.08)`.
- Labels: tabular figures (`font-variant-numeric: tabular-nums`), >= 28 px at 1080p.
- Always label units ("USD", "%", "users") near the chart title or axis.
- Highlight the one data point that matters: accent color on one bar/point, others muted (`rgba(255,255,255,.25)`).
- Source line: bottom-left, 20-22 px, 50% opacity ("Source: ...").

## 5. Layout Specs

| Format | Canvas | Chart area |
| --- | --- | --- |
| 16:9 | 1920x1080 | x 120-1800, y 220-880 (title 120-200, source 980-1040) |
| 9:16 | 1080x1920 | x 72-1008, y 320-1500 (clear top 170, bottom 400 for UI) |
| 1:1 | 1080x1080 | x 70-1010, y 180-940 |

- Background `#0B0D12` or `#F4F1EA`; one accent `#E5B94C` + one muted gray.
- Typography: Inter / Manrope, title 64-96 px, subtitle 32-40 px.

## 6. Export Commands

```bash
# preview still at a frame
npx remotion still src/index.ts BarChart out/frame.png --frame=45
# render video
npx remotion render src/index.ts BarChart out/chart.mp4 --codec=h264 --crf=16 --pixel-format=yuv420p
# alpha webm
npx remotion render src/index.ts BarChart out/chart.webm --codec=vp9 --pixel-format=yuva420p --transparent
```
- Set `--fps=30` (or 60), `--width/--height` from the composition `id` config.
- Run `npx remotion studio` to scrub timing; use `--concurrency` on a multi-core machine.

## 7. Anti-Patterns

- Data changing at the same time as the bar (unreadable).
- Spring overshoot on numeric values (shows a wrong number briefly).
- More than 10 bars/labels on one screen (overlap, cramped).
- No hold after settling (viewer can't read the final value).
- 3D pie charts, gradients in series colors, drop shadows on bars.
- Axis truncated to exaggerate a tiny difference without a clear "truncated" note.
- Animated numbers not matching the bar length.
- Font not tabular -> numbers jitter while counting.

## 8. QA Checklist

1. Critically-damped springs (damping 200) on all value/number animation.
2. Final value holds >= 1.5s.
3. Units, source and period labeled.
4. Tabular numerals; labels don't overlap.
5. Highlight on one key data point; rest muted.
6. Rendering determinism: same frame renders identical (no `Math.random()` without `random(seed)`).
7. Text safe zones respected for 9:16 (top 170 px, bottom 400 px).
8. Rendered still at settle frame reviewed at phone size.
