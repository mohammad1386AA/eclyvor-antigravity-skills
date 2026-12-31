---
name: ae-expressions-toolkit
description: Ready-to-use After Effects expressions for motion designers - wiggle with control, loopOut variants, text auto-fit, animator-based counters, time remap easing, null-driven camera rigs, random-but-stable values and property linking. Copy-paste snippets with parameter notes.
---

# AE Expressions Toolkit

Expressions make AE rigs controllable and consistent. Every snippet below is ES3-safe for AE CC 2019+ (no optional chaining, no arrow functions), performance-friendly, and documented with the property it belongs on.

## 1. Essentials

```javascript
// WIGGLE with separate controls (position)
wiggle(freq = thisComp.layer("CTRL").effect("Freq")("Slider"), amp = thisComp.layer("CTRL").effect("Amp")("Slider"))
// for 2D only: [wiggle(2,10)[0], wiggle(0.8,6)[1]]

// LOOP (all loop types)
loopOut("cycle");      // repeats
loopOut("pingpong");   // back and forth
loopOut("offset");     // continues accumulating
loopOut("continue");   // extrapolates velocity
loopOut("cycle", 2);   // loop everything before the last 2 keyframes

// TIME FREEZE on a frame
valueAtTime(1.35);

// EASED RANDOM without jitter at the keyframes (stabilize)
seedRandom(index, true);

// CLAMP
clamp(value, 0, 100);

// LINEAR REMAP (input range -> output range)
linear(thisComp.layer("CTRL").effect("Progress")("Slider"), 0, 100, 0, 1920);
// EASED REMAP (the go-to for UI motion)
ease(t, 0, 100, 0, 1);
// smoother: ease(t, 0, 100, 0, 1) is a bezier; for cubic use:
function cubicEase(t){ t = clamp(t,0,1); return 1 - Math.pow(1 - t, 3); }
cubicEase(thisComp.layer("CTRL").effect("Progress")("Slider")/100);
```

## 2. Text Utilities

```javascript
// AUTO-FIT text box (place on Transform > Scale)
var w = thisComp.layer("CTRL").effect("BoxWidth")("Slider");
var t = text.sourceText.style;
[t.fontSize * Math.min(1, w / thisLayer.sourceRectAtTime().width)];
// simpler (Scale): s = Math.min(100, 100 * w / thisLayer.sourceRectAtTime().width); [s, s]

// TYPE-ON (place on Source Text; keyframe "Progress" 0-100)
var full = "Your text here";
var p = thisComp.layer("CTRL").effect("Progress")("Slider");
full.substr(0, Math.round(full.length * p / 100));

// COUNTER with commas (Source Text)
var n = Math.round(thisComp.layer("CTRL").effect("Number")("Slider"));
n.toString().replace(/\B(?=(\d{3})+(?!\d))/g, ",");

// WORD-BY-WORD from an array, tied to a slider
var words = ["Cut", "Faster", "Feel", "More"];
var idx = Math.floor(clamp(thisComp.layer("CTRL").effect("Word")("Slider"), 0, words.length - 1));
words[idx];

// RIGHT-TO-LEFT / PERSIAN line-height fix (Source Text + Paragraph)
// turn on "Right to Left" in Paragraph panel; then:
text.sourceText.style.setText("متن فارسی").setAutoLeading(false).setLeading(64);
```

## 3. Layer Linking and Rigging

```javascript
// Follow a null with offset + damping lag (Position)
var t = target = thisComp.layer("FollowNull");
var d = 0.15; // lag seconds
t.toComp(t.transform.pointOnPath(0)) // for paths; for simple lag:
target.transform.position.valueAtTime(time - d);

// Always face a layer (rotation)
var a = thisComp.layer("Target").transform.position;
var b = thisLayer.transform.position;
radiansToDegrees(Math.atan2(a[1]-b[1], a[0]-b[0])) + 90; // +90 if art points up

// Distance-based scale
var d = length(thisComp.layer("Target").transform.position, thisLayer.transform.position);
linear(d, 200, 1200, 120, 40);

// Parented layer local-to-comp position
thisComp.layer("Object").toComp([0,0]);
```

## 4. Auto-Animation From One Slider

```javascript
// Progress 0-1 drives position, scale, opacity and rotation with different curves
var p = thisComp.layer("CTRL").effect("Progress")("Slider"); // 0..100
var t = clamp(p/100, 0, 1);
var e = 1 - Math.pow(1 - t, 3);
// Position: linear(e, 0, 1, [960, 1400], [960, 960])
// Scale:    [80 + 20*e, 80 + 20*e]
// Opacity:  linear(t, 0, 0.35, 0, 100)   // fade in the first third
// Rotation: linear(e, 0, 1, -8, 0)
```

## 5. Math Helpers (paste once in a control null's Slider → "Expression Control")

```javascript
function clamp(v, a, b){ return Math.min(Math.max(v, a), b); }
function remap(v, a, b, c, d){ return c + (d - c) * clamp((v - a) / (b - a), 0, 1); }
function easeOutCubic(t){ t = clamp(t, 0, 1); return 1 - Math.pow(1 - t, 3); }
function easeInOutSine(t){ t = clamp(t, 0, 1); return -(Math.cos(Math.PI * t) - 1) / 2; }
function elastic(t){ t = clamp(t,0,1); return t===0?0:t===1?1:Math.pow(2,-10*t)*Math.sin((t*10-0.75)*(2*Math.PI/3))+1; }
```

## 6. Performance Rules

- Prefer one **Control null** with Slider/Checkbox/Color effects and link everything to it; never scatter 40 keyframes.
- Avoid heavy expressions on precomps that run per-pixel effects; sample at 30 Hz? AE expressions run per frame, so keep them O(1) - no loops over 1000 items.
- Use `seedRandom(index, true)` for stable randomness across frames.
- Convert to keyframes (Keyframe Assistant > Convert Expression to Keyframes) before rendering a heavy scene on a farm.
- Turn off expressions-in-slow-render? Use Draft 3D for layout previews.

## 7. Common Errors and Fixes

| Error | Cause | Fix |
| --- | --- | --- |
| `undefined value used in expression` | layer null / renamed | reference by index or rename-safe comment |
| `Cannot read property` | property path typo | use pick-whip (`Effect("X")("Slider")`) |
| Expression runs at 0 opacity | readability/visibility toggles | enable the eye for expression |
| 1-line text cut off | text overflow | use the auto-fit scale expression |
| Different results on other machines | font missing | Convert to Outlines or install fonts |
| Slow timeline | heavy `wiggle` + per-pixel | pre-render / convert to keyframes |

## 8. QA Checklist

1. No hard-coded absolute paths; all controls driven by one CTRL null.
2. Expression errors list is empty (AE shows a yellow banner on the layer).
3. `clamp`/`seedRandom` used so values don't blow up at frame 0.
4. Text fits at all sizes tested (1920, 1080, 1080x1920).
5. Expressions pre-rendered or converted where render time > 5 min.
6. Preview at half-res and full-res looks identical in layout.
7. Persian/Arabic text direction verified in Render (RTL paragraphs, no broken shaping).
