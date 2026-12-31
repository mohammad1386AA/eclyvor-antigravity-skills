---
name: ecommerce-product-page-cro
description: Optimizes ecommerce product pages for conversion - above-the-fold layout, gallery/zoom, price/shipping clarity, trust signals, CTA hierarchy, sticky add-to-cart on mobile, FAQ/schema and A/B test ideas. Use when building or auditing a PDP.
---

# Ecommerce Product Page CRO

A product page answers five questions in order: **What is it? How much? When will it arrive? Why should I trust you? What do I click?** Remove friction on each and conversion rises.

## 1. Above the Fold (mobile-first order)

1. Breadcrumb (short) / back link.
2. Gallery (see section 2).
3. Product title (H1, 22-28 px, includes key variant).
4. Price (current, large; compare-at struck; unit price if relevant) + stock status ("In stock — ships today").
5. Rating stars + review count (link to reviews).
6. Variant selectors (size/color) as **visible swatches/buttons**, not hidden dropdowns. Show availability per variant (strikethrough out-of-stock).
7. Primary CTA button: full-width on mobile, 48-56 px tall, high-contrast, "Add to cart" - one primary color.
8. Secondary micro-actions: quantity, "Buy now" (optional), delivery estimate line with a date ("Order in 2h → arrives Tue–Thu"), shipping cost, returns.
9. Trust row: payment badges, warranty/return window, secure checkout.

Nothing promotional (banners, discount popups) may cover the price or CTA on mobile.

## 2. Gallery Rules

- 5-8 images: 1 hero on white/neutral, 2-3 lifestyle/in-use, 1 scale reference, 1 detail macro, 1 packaging/what's-in-the-box.
- First image must be the product, sharp, at correct aspect ratio (1:1 or 4:5); consistent background across images.
- Swipeable carousel on mobile with dots/counter; thumbnails on desktop (vertical strip left of the main image).
- Zoom on desktop hover (2-2.5x) and pinch on mobile; a video if it demonstrates the product (short, 5-15 s).
- Image weight: AVIF/WebP, responsive `srcset`; first image `fetchpriority="high"`; all with width/height.
- Alt text describes the product ("Black leather wallet, open, showing card slots").
- Variant images: selecting color/size updates the gallery.

## 3. Price, Offers, and Urgency (honest only)

- Show price + compare-at + a one-line value justification ("$39 — includes 2 refills").
- Shipping: calculate before the CTA ("Free shipping over $50" or "Shipping $6"), or show "Shipping calculated at checkout" only if unavoidable (it hurts conversion).
- Delivery date estimate with a real range; show cut-off time for same-day processing.
- Urgency only if true: real stock count ("3 left"), real sale end date. No fake countdowns (trust loss, ad-policy risk).
- Installments / BNPL if available ("4 payments of $9.75").
- Currency/region auto-detect; don't show USD to Iranian/international visitors if you sell locally.

## 4. CTA Hierarchy and Sticky Bar

| Element | Spec |
| --- | --- |
| Primary | "Add to cart" (brand solid), width 100% on mobile, 48-56 px tall |
| Secondary | "Buy now" outline or text link |
| Tertiary | Wishlist icon (heart) top-right of the gallery |
| Sticky mobile bar | Bottom bar 64-72 px + safe-area, showing price + CTA; appears after the main CTA scrolls out |

- Button text: verb + outcome ("Add to cart", "Pre-order now"), never "Submit".
- Disabled state clearly shows which variant is missing ("Select a size").
- After add-to-cart: micro-confirmation (toast/drawer) with the cart link and a "Continue shopping" option; never redirect abruptly.

## 5. Trust & Social Proof

- Reviews: star summary + count near the price; 3-5 highlights (most helpful) with verified badge; allow filtering by rating; photos from customers (UGC) are the strongest.
- Rating: use `AggregateRating` structured data (and `Product`/`Offer` schema) - rich results.
- Trust: return policy (days, conditions), warranty, secure payment icons, contact (WhatsApp/email), FAQ answering shipping/returns/sizing.
- Stock and shipping origin: clear if shipping from abroad (delivery time!).
- "Free returns" is a conversion driver; if you have it, state it next to the CTA.

## 6. Description and Information Architecture

- Short lead paragraph (2-3 lines, benefit-led) above the fold on desktop, just below CTA on mobile.
- Bullet list of 5-7 specs/benefits (scannable) - what it is, size/weight/material.
- Accordion sections: Details, Shipping & returns, Care, FAQ.
- Size guide link next to size selectors (a real chart, not a generic).
- Comparison table vs alternatives (if applicable).
- Sticky in-page nav (Overview, Reviews, Shipping, FAQ) on desktop.

## 7. Mobile Specifics

- Sticky add-to-cart bar; gallery swipe with counter; variant buttons large enough (44 px+).
- Accordions collapsed by default except the key info.
- Checkout: keep the same visual style; show progress steps; offer express options first.
- Speed: LCP < 2.5 s, CLS < 0.1, INP < 200 ms; compress images; defer reviews widget if slow.
- Keyboard: numeric quantity, correct input types.

## 8. Measurement & A/B Ideas

Track: view -> add-to-cart rate, ATC -> checkout, checkout -> purchase, exit rate on the PDP, scroll depth, CTA click. Benchmark ATC 8-15% for decent traffic.
Test in order of expected impact: (1) hero image/gallery, (2) CTA copy/color/sticky bar, (3) shipping clarity, (4) reviews placement, (5) price presentation/offers.

## 9. Anti-Patterns

- Popup newsletter modal within 3 seconds on mobile.
- Hidden variant selector in a dropdown; price only revealed after choosing.
- Fake urgency timers / fake stock counts.
- 10 MB hero images hurting LCP.
- "Add to cart" below 4 screens of description.
- Horizontal scroll on mobile or a tiny 32 px CTA.
- No shipping cost or delivery time until checkout.
- Stock photos as "reviews" or unverifiable claims.
- Autoplay video with sound.

## 10. QA Checklist

1. Above-the-fold: gallery, title, price, variants, rating, CTA, delivery estimate, trust row.
2. Gallery 5-8 images with accurate alt text, responsive, first image priority; total image weight < 1 MB.
3. CTA full-width mobile, 48-56 px, disabled state explains missing selection.
4. Sticky mobile add-to-cart bar with safe-area padding, price + CTA.
5. Shipping cost + delivery date visible before the CTA.
6. Variant availability shown; out-of-stock variants marked but selectable to notify.
7. Reviews near the price, verified badges, UGC photos, structured data present.
8. Accordion content (details/shipping/returns/size guide) accurate and complete.
9. Mobile: no overlays on CTA/price, LCP < 2.5s, CLS < 0.1.
10. Schema: Product, Offer, AggregateRating, BreadcrumbList validate in Rich Results Test.
