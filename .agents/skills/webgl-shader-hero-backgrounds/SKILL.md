---
name: webgl-shader-hero-backgrounds
description: Builds tasteful WebGL/shader hero backgrounds - GPU noise/gradient/silk/flow fields, Three.js or raw WebGL setup, performance caps (DPR, resize, pause off-screen), fallbacks for no-WebGL/reduced motion and integration with hero text contrast. Use for premium landing pages that need a signature background.
---

# WebGL Shader Hero Backgrounds

A shader background should be **abstract, slow and dark enough for text**. The common failure is a busy rainbow noise shader fighting the headline. Think of it as a living gradient, not a demo reel.

## 1. What to Build (safe choices)

| Look | Technique | Notes |
| --- | --- | --- |
| Flowing gradient / aurora | 3-4 color mix driven by fbm noise + time | best default, subtle |
| Silk / liquid metal | domain-warped fbm, soft specular band | luxury product hero |
| Particle field | 500-2000 points, slow drift, additive | tech/AI feel |
| Grid/line warp | sine-displaced grid lines | dev tools, data |
| Film grain + vignette layer | post pass | hides banding |
| Subtle noise canvas | 2D canvas with noise (no WebGL needed) | cheapest fallback |

Avoid: full-screen raymarching, 4K textures, multiple render targets, post-processing chains (bloom/DOF) on a landing hero.

## 2. Minimal Setup (raw WebGL or Three.js)

Three.js minimal:
```js
import * as THREE from "three";
const canvas = document.querySelector("#hero-gl");
const renderer = new THREE.WebGLRenderer({ canvas, antialias: false, alpha: true, powerPreference: "high-performance" });
const scene = new THREE.Scene();
const camera = new THREE.OrthographicCamera(-1, 1, 1, -1, 0, 1);
const uniforms = { uTime: { value: 0 }, uRes: { value: new THREE.Vector2() }, uColorA: { value: new THREE.Color("#0B0B0D") }, uColorB: { value: new THREE.Color("#1B1B22") }, uAccent: { value: new THREE.Color("#E5B94C") } };
const mat = new THREE.ShaderMaterial({
  uniforms,
  vertexShader: `varying vec2 vUv; void main(){ vUv = uv; gl_Position = vec4(position.xy, 0.0, 1.0); }`,
  fragmentShader: `
    precision highp float;
    varying vec2 vUv; uniform float uTime; uniform vec2 uRes;
    uniform vec3 uColorA, uColorB, uAccent;
    float hash(vec2 p){ return fract(sin(dot(p, vec2(127.1, 311.7))) * 43758.5453); }
    float noise(vec2 p){ vec2 i = floor(p), f = fract(p); f = f*f*(3.0-2.0*f);
      return mix(mix(hash(i), hash(i+vec2(1,0)), f.x), mix(hash(i+vec2(0,1)), hash(i+vec2(1,1)), f.x), f.y); }
    float fbm(vec2 p){ float v = 0.0, a = 0.5; for(int i=0;i<5;i++){ v += a*noise(p); p *= 2.02; a *= 0.5; } return v; }
    void main(){
      vec2 uv = vUv; vec2 p = uv * vec2(uRes.x/uRes.y, 1.0) * 2.2;
      float t = uTime * 0.06;
      float n = fbm(p + vec2(t, -t*0.6) + fbm(p*1.5 + t) * 0.8);
      float band = smoothstep(0.35, 0.85, n);
      vec3 col = mix(uColorA, uColorB, uv.y + n*0.3);
      col += uAccent * band * 0.10;                       // accent glow at 10%
      col *= smoothstep(1.1, 0.25, length(uv - 0.5));     // vignette
      gl_FragColor = vec4(col, 1.0);
    }`,
});
scene.add(new THREE.Mesh(new THREE.PlaneGeometry(2, 2), mat));
function resize() {
  const dpr = Math.min(window.devicePixelRatio || 1, 1.5);   // cap DPR
  const w = canvas.clientWidth, h = canvas.clientHeight;
  renderer.setPixelRatio(dpr); renderer.setSize(w, h, false);
  uniforms.uRes.value.set(w * dpr, h * dpr);
}
resize(); addEventListener("resize", resize);
let visible = true, raf = 0, t0 = performance.now();
new IntersectionObserver(([e]) => { visible = e.isIntersecting; if (visible) loop(); }).observe(canvas);
function loop(now = performance.now()) {
  if (!visible) return;
  uniforms.uTime.value = (now - t0) / 1000;
  renderer.render(scene, camera);
  raf = requestAnimationFrame(loop);
}
loop();
```
- Use **orthographic full-screen plane** (single quad) - no 3D camera, no geometries.
- `antialias: false` (it's a full-screen gradient, not edges), `powerPreference: "high-performance"`.
- Cap DPR at 1.5 (mobile 1.25-1.5) - DPR 3 triples fragment cost for invisible gain.

## 3. Performance Rules

- Cap the render resolution: `canvas.width = min(clientWidth * dpr, 1600)`; CSS scales it up (gradients tolerate this).
- Throttle to 30 fps on mobile by skipping frames: `if (now - last < 33) { requestAnimationFrame(loop); return; }`.
- Pause when off-screen (IntersectionObserver) and on `visibilitychange`; cancel rAF on unmount.
- No per-frame allocations: uniform values set in place; avoid `new Vector2()` inside the loop.
- Limit loops in the shader (fbm 4-5 octaves max); avoid `pow`, `atan` where possible.
- Total page JS budget: keep Three.js (or raw WebGL ~2-4 KB) out of the critical path - dynamically `import()` after first paint, and the hero must render fine without it (CSS gradient fallback).
- Test on a mid-range Android: target 30-60 fps at 1080p-class resolution.

## 4. Text Contrast & Overlay

- Always place a **scrim** over the shader behind text: `linear-gradient(180deg, rgba(11,11,13,.55), rgba(11,11,13,.85))` or a radial dark patch behind the headline.
- Verify contrast >= 4.5:1 on the brightest frame of the animation (screenshot at several times).
- Keep the accent color at <= 10-15% contribution; the background should stay dark/low-chroma.
- Vignette in the shader (`smoothstep` on distance from center) focuses attention and hides tiling.

## 5. Fallbacks and Accessibility

- If WebGL fails (`canvas.getContext("webgl")` null): show a CSS gradient (`background: radial-gradient(...)`) - same palette, static.
- `prefers-reduced-motion: reduce`: render a single static frame (draw once, no loop) or just the CSS gradient.
- `prefers-reduced-data` / Save-Data: skip loading Three.js, use the CSS fallback.
- `canvas` has `aria-hidden="true"` (decorative) and `pointer-events: none`.
- Do not block LCP: the shader canvas is background, the headline text is real HTML on top.
- Battery: pause on `visibilitychange` hidden.

## 6. Anti-Patterns

- Full-screen rainbow plasma noise (unreadable text, 2010 demo vibe).
- WebGL shader blocking first paint (huge bundle in the critical path).
- DPR 3, 4K canvas, 60 fps on mobile (battery, thermal throttling).
- Using a 3D model library for a gradient background.
- No CSS fallback for no-WebGL devices.
- Text directly on the animated background without a scrim.
- Forgetting `cancelAnimationFrame` on route change (background loops for the next page).
- Adding mouse-follow particle trails that cause INP spikes on interaction.

## 7. QA Checklist

1. Scene: single full-screen quad + orthographic camera; no post-processing chain.
2. Fragment shader: fbm <= 5 octaves; accent contribution <= 10-15%; vignette applied.
3. DPR capped (<= 1.5), canvas width <= 1600 px, mobile throttled to 30 fps.
4. Paused off-screen (`IntersectionObserver`) and when tab hidden; rAF cancelled on unmount.
5. Dynamic `import()` of the 3D lib after first paint; CSS gradient fallback if WebGL fails.
6. `prefers-reduced-motion`: static single frame.
7. Canvas `aria-hidden`, `pointer-events: none`; headline is HTML with a scrim.
8. Text contrast >= 4.5:1 across frames (screenshot 3 moments).
9. Mobile mid-range device: 30+ fps, no thermal throttling after 30 s.
10. Bundle impact: shader code <= ~10-15 KB gzip (raw WebGL) or Three.js lazy-loaded.
