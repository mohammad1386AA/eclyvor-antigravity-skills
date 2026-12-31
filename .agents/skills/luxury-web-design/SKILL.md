---
name: luxury-web-design
description: >-
  Builds polished, responsive, agency-grade single-page websites, landing pages,
  and interactive web demos. Use when asked to design or build a website,
  portfolio, store demo, or landing page. Don't use for backend APIs or video editing.
---
> **Global Taste Rule:** Always enforce root [AGENTS.md](../../../AGENTS.md) — anti-AI-slop, asymmetric human pacing, organic texture, zero template clichés.

# Luxury Web Design Skill

Follow these standards whenever designing and building a website or landing page.

## 1. Visual Architecture & Palette
- Choose a cohesive, high-contrast palette anchored to the brand (default dark luxury: deep obsidian `#090A0E`, elevated surface `#11141C`, champagne gold accent `#E5B94C`, warm off-white text `#F5F2EB`, muted secondary `#A6A9B5`).
- For Persian/Arabic sites, always set `dir="rtl"` and load `Vazirmatn` from Google Fonts with proper fallback. For English sites, pair a bold display font (`Space Grotesk` or `Syne`) with a clean body font (`Inter`).
- Use subtle glassmorphism (`backdrop-filter: blur(16px)`), 1px hairline borders (`rgba(255,255,255,0.08)`), and generous vertical spacing.

## 2. Layout & Conversion Structure
- **Above the fold:** Clear headline, one crisp value proposition line, 1 primary CTA + 1 secondary CTA, and a visual focal point (product/preview card or interactive widget).
- **Social proof / stats strip:** Keep stats concise, scannable, and clearly marked as demo/placeholder when real metrics are not provided.
- **Interactive value:** Include at least one genuinely useful interactive section (filterable gallery, modal preview, pricing estimator, cart drawer, or live FAQ accordion).
- **Navigation:** Sticky translucent header on desktop; clean drawer/hamburger menu on mobile (`<= 768px`).

## 3. Assets & Zero-Breakage Rules
- Never leave broken `<img>` URLs, empty placeholder boxes, or `lorem ipsum` text.
- Prefer self-contained SVG icons, CSS visuals, or verified local/embedded assets.
- Use smooth, GPU-friendly micro-interactions (`transform`, `opacity`, `cubic-bezier(0.22, 1, 0.36, 1)`) and respect `prefers-reduced-motion`.

## 4. Mandatory QA Before Delivery
1. Verify zero JavaScript console errors.
2. Check both **desktop (`1440×900`)** and **mobile (`390×844`)** viewports:
   - No horizontal overflow (`scrollWidth <= innerWidth`).
   - No clipped text, truncated headlines, or overlapping cards/badges.
   - Readable contrast on every button, input, and caption.
3. Inspect screenshots visually before delivering the final file.
