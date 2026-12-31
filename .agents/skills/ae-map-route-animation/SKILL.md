---
name: ae-map-route-animation
description: Animates routes on maps in After Effects - flat map styles, Trim Paths route draw, dashed lines, pins and tooltips, camera zoom-to-route and timeline tie-ins. Use for documentary geography, travel reels, logistics and explainer maps.
---

# AE Map Route Animation

A map beat answers **"where" in under 4 seconds**. Get a clean flat basemap, draw the route with Trim Paths, pop pins, and let a subtle zoom toward the destination carry the arrival.

## 1. Basemap Preparation

| Source | Style | Notes |
| --- | --- | --- |
| OpenStreetMap export / QGIS | Custom: land `#1A1D21`, water `#0F1A22`, roads `#2A2F36`, labels muted | Dark theme for video |
| Mapbox Studio (static snapshot) | Light or dark custom style | Export 4K PNG tile mosaic |
| Snazzy Maps / Stamen tiles | Quick alternative | Check license (Stamen -> Stadia, attribution) |
| Google Earth Studio | For 3D flyover beats | Requires Earth Studio account |

- Render the map **2-3x the needed resolution** (e.g. 3840x2160 for a 1920x1080 comp) so zooms stay sharp; or keep the map as a vector in AE (AI -> shapes).
- Remove clutter: hide POIs, transit, street labels; keep country/city names only.
- Attribution: small "© OpenStreetMap contributors / Mapbox" line at 20-22 px, 50% opacity, bottom corner.
- Persian map labels: use Vazirmatn; for English names, keep Latin.

## 2. Route Draw (Trim Paths)

1. Use the **Pen tool** to trace the route on its own shape layer (`Shape Layer > Path`), in the right direction (origin -> destination).
2. Add `Trim Paths`: keyframe `End` 0 -> 100 over **1.2-2.0s** (long routes) or 0.6-1.0s (city-level), with ease-in-out.
3. Stroke: 6-10 px at 1080p, `#E5B94C` or brand accent, round caps & joins; add a subtle glow (radius 12-24 px, 30-50%).
4. Add a **moving dot**: duplicate the route path, trim `Start` = `End` - small offset, or use `Create Nulls from Paths > Trace Path` and keyframe progress to drive a circle marker. The dot leads the line like a "live" route.
5. Dashed option: `Stroke > Dashes` 16/12, animate `Offset` for a "marching ants" direction flow.

## 3. Pins and Tooltips

- Pin: a simple circle 16-24 px + ring pulse (scale 100 -> 180%, opacity 100 -> 0 over 0.5s) when the route arrives; or a teardrop shape 32-44 px with a 12 px shadow.
- Tooltip: rounded rect 12 px radius, dark `#0B0D12` at 88%, text 32-40 px, a 5-8 px stem to the pin. Appear with scale 0.9 -> 1.0 + opacity over 6-8 frames.
- City labels: 28-36 px, appear when the pin pops; hide the original basemap label to avoid double labels.
- Only 1-3 pins per beat; more is noise.

## 4. Camera Moves on the Map

- Lay out the route inside a **4K map comp** (3840x2160) and place it in a 1080p comp at 50-70% scale; animate position/scale of the map layer.
- Move: zoom 1.0 -> 1.4-2.0 toward the destination with ease-in-out over 1.5-3s; pan so the route stays in the middle third.
- Add a slight 3D tilt (rotateX 25-35°, perspective 45-55 mm) only for stylized "control room" maps; flat is safer for documentary.
- End framing: destination pin in the upper third, leaving space for a text card in the lower third.

## 5. Map Beat Timing (5s)

| Time | Event |
| --- | --- |
| 0.0-0.3s | Map in (scale 0.98 -> 1.0 / fade) + region label |
| 0.3-0.6s | Origin pin pulse |
| 0.6-2.2s | Route draws origin -> destination, moving dot leads |
| 2.2-2.5s | Destination pin pulse + camera settles |
| 2.5-4.0s | Tooltip/label + distance/date stat (e.g. "2,400 km") |
| 4.0-5.0s | Cut (or push into the next scene via zoom-through on the pin) |

## 6. Data Accuracy

- Distances, dates, borders and place names must match a reliable source; double-check disputed borders and labels (use the naming from the broadcaster/editorial style).
- Don't draw a route through a body of water or a border if the story says otherwise; compare against the source.
- Include a source line if map data is specific ("Source: OSM / Natural Earth").

## 7. Anti-Patterns

- Blurry basemap (upscaled 1080p map zoomed 2x).
- Route with straight lines between 3 cities (flight-path style lines are fine only if intentional).
- Glowing neon-red route on a default Google Maps palette (generic).
- 6+ pins at once.
- Route draws over 5s (viewer has moved on).
- No attribution line.
- English city names over Persian speech, or Persian on an English map without consistency.
- Pin pop using a bouncy cartoon elastic (clashes with documentary tone).

## 8. QA Checklist

1. Basemap rendered >= 2x comp size (or vector); sharp at the max zoom.
2. Route drawn 0.6-2.0s ease-in-out; stroke 6-10 px with accent color.
3. Moving dot follows the path (or dashes flow in the right direction).
4. Pins pulse once on arrival; tooltip legible at phone size.
5. Camera move keeps the route and destination in the frame; ends with space for text.
6. Names/distances/dates verified; attribution line present.
7. Map palette matches the video grade (dark on dark, light on light).
8. No clutter labels from the basemap (POIs, transit, etc.).
