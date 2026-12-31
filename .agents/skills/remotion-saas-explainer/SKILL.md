---
name: remotion-saas-explainer
description: Builds full SaaS explainer/promo videos in Remotion code - scene sequencing with <Series>/<Sequence>, spring-based UI mockups, transitions, typed props for white-label variants and voiceover sync. Use for product promos, feature reveals and social cutdowns coded in React.
---

# Remotion SaaS Explainer

Code-driven explainers scale: one composition + props -> 10 language/variant renders. Structure the video as **scenes with fixed durations** computed from a `fps`, animate everything with `spring`/`interpolate`, and keep timings in one config so cuts stay on the beat.

## 1. Architecture

```
src/
  index.ts            registerRoot(RemotionRoot)
  Root.tsx            <Composition id="Promo" component={Promo} durationInFrames={1350} fps={30} width={1920} height={1080} defaultProps={...} />
  Promo.tsx           <Series> of scenes
  scenes/Hook.tsx, Problem.tsx, Feature.tsx, CTA.tsx
  components/GlassCard.tsx, Cursor.tsx, Typewriter.tsx, Counter.tsx
  theme.ts            colors, fonts, spacing, easings
  timing.ts           scene durations in seconds
```

```tsx
export const Promo: React.FC<{ title: string; accent: string }> = (p) => (
  <AbsoluteFill style={{ background: theme.bg }}>
    <Series>
      <Series.Sequence durationInFrames={sec(3)}><Hook {...p} /></Series.Sequence>
      <Series.Sequence durationInFrames={sec(6)}><Problem {...p} /></Series.Sequence>
      <Series.Sequence durationInFrames={sec(14)}><Feature {...p} /></Series.Sequence>
      <Series.Sequence durationInFrames={sec(4)}><CTA {...p} /></Series.Sequence>
    </Series>
  </AbsoluteFill>
);
const sec = (s: number) => Math.round(s * 30);
```

## 2. State-Safe Animation (inside each scene)

- Scene-local frame: `useCurrentFrame()` inside a `<Series.Sequence>` restarts at 0 for that scene - good.
- Spring config: UI pops `{damping: 14, mass: 0.6, stiffness: 180}` (slight overshoot), slides `{damping: 200}`.
- Entrance: `opacity: interpolate(f, [0,10],[0,1],clamp)`, `translateY: interpolate(f,[0,12],[24,0], {...clamp, easing: Easing.out(Easing.cubic)})`.
- Exit: `interpolate(f, [dur-10, dur], [0,1])` for opacity, or let cut scenes hard-cut on beats.
- Stagger list items: `delay = i * 4`.

## 3. UI Mockups in Code

- Build real HTML/CSS UI (divs, real numbers, realistic names) rather than screenshots - it stays crisp at 4K.
- Glass card: `background: rgba(255,255,255,.06); border: 1px solid rgba(255,255,255,.14); borderRadius: 24; backdropFilter: "blur(24px)"; boxShadow: "0 30px 80px rgba(0,0,0,.45)"`.
- Perspective: wrap in `style={{ perspective: 1600 }}` and `transform: "rotateY(-8deg) rotateX(4deg)"`; spring the angle in from -14deg.
- Cursor component: SVG arrow, moves along `interpolate` paths between `[x1,y1] -> [x2,y2]` with `Easing.inOut(Easing.cubic)`; click = scale 0.9 for 2 frames + ripple ring `scale 1->2`, `opacity 0.6->0`.
- Typewriter: `text.slice(0, Math.round(text.length * interpolate(f,[0,30],[0,1],clamp)))` with a blinking caret.

## 4. Transitions Between Scenes

Wrap each scene with an `<AnimatedScene>` that combines:
- Enter: opacity + translateY(24 -> 0) over 12 frames.
- Exit: opacity (1 -> 0) + scale (1 -> 1.04) over 10 frames on `<AbsoluteFill>`.
Or cut hard on a beat - faster and modern.
- Crossfade via overlap (negative `from` on Series.Sequence) is tricky; simpler: `<TransitionSeries>` from `@remotion/transitions` (`fade()`, `slide()`, `wipe()`, `clockWipe()`).

```tsx
import { TransitionSeries, linearTiming } from "@remotion/transitions";
import { slide } from "@remotion/transitions/slide";
<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={90}>...</TransitionSeries.Sequence>
  <TransitionSeries.Transition presentation={slide({ direction: "from-right" })} timing={linearTiming({ durationInFrames: 12 })} />
</TransitionSeries>;
```

## 5. Audio and Timing

- `<Audio src={staticFile("music.mp3")} volume={(f) => interpolate(f, [0, 15, dur-15, dur], [0, 0.8, 0.8, 0])} />`; keep music around -18 LUFS under VO.
- VO: `<Audio src={staticFile("vo.mp3")} />`; align scene durations to the VO transcript timestamps; don't cram more text per scene than the VO says.
- SFX: `<Sequence from={atFrame}><Audio src={staticFile("whoosh.wav")} volume={0.4} /></Sequence>`.
- Master in <Audio> volumes, then check the rendered LUFS with ffmpeg: `ffmpeg -i out.mp4 -af loudnorm=print_format=json -f null -`.

## 6. White-Label Variants with Props

```ts
export type PromoProps = { brandName: string; accent: string; headline: string; cta: string; logo: string };
```
- Pass with `--props='{"brandName":"Acme","accent":"#E5B94C"}'` to `npx remotion render`.
- Keep fonts via `@remotion/google-fonts` or `staticFile`; avoid system fonts.
- Use `calculateMetadata` to size `durationInFrames` from VO audio duration: `await getAudioDurationInSeconds(staticFile("vo.mp3")) * fps`.

## 7. Render Commands

```bash
npx remotion studio src/index.ts
npx remotion render src/index.ts Promo out/promo.mp4 --codec=h264 --crf=16 --pixel-format=yuv420p --concurrency=4
npx remotion render src/index.ts Promo out/promo_9x16.mp4 --width=1080 --height=1920 --scale=0.5625
npx remotion still src/index.ts Promo out/cta.png --frame=1290
```
- Render stills at key frames before the full render (saves time catching layout bugs).
- Use `--gl=angle` (or `swangle` on servers) for WebGL canvases.

## 8. Anti-Patterns

- Timings hard-coded in frames scattered across 15 files (use `timing.ts` in seconds).
- Scrubbing cost: heavy DOM with 100+ animated nodes per frame.
- Background screenshots instead of code UI (blurry at zoom).
- Unbounded loops or `Math.random()` without `random(seed)` (non-determinism breaks render).
- Text on screen not matching VO (confusing).
- Every element springing (visual noise) - spring only 1-2 hero elements per scene.
- Music louder than the voice; no loudness check.
- CTA shorter than 2.5s.

## 9. QA Checklist

1. Scene durations in one timing file; total matches the intended runtime.
2. Stills at 5 key frames reviewed (no overflow/clipping of long strings).
3. `--props` variant renders a different brand without code edits.
4. No `Math.random()` unseeded; render is deterministic.
5. Audio: VO -16 LUFS, music ducked, master -14 LUFS, -1 dBTP.
6. 9:16 cutdown rendered (via `--width/--height` with a responsive layout).
7. Fonts loaded via `@remotion/google-fonts`/`staticFile` (no fallback flash).
8. CTA holds >= 2.5s.
