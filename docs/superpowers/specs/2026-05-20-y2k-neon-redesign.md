# BTStore — Neon/Y2K Redesign Spec

**Date:** 2026-05-20  
**Status:** Approved

## Goal

Apply a unified Neon/Y2K visual theme across all 12 HTML pages. Target audience: teenagers. The current Pico.css default look is too plain; the new style should feel energetic, bold, and futuristic.

## Design Direction

Dark purple background, neon pink-to-cyan gradient accents, heavy typography, glowing borders. Inspired by Y2K aesthetics and Gen Z streetwear brands.

## Color Palette

| Token | Value | Usage |
|---|---|---|
| `--bg` | `#1c1a2e` | Page background |
| `--bg-nav` | `#13112a` | Nav + footer background |
| `--bg-card` | `#2a2845` | Cards, articles |
| `--border` | `#3a3860` | Card/nav borders |
| `--text` | `#ffffff` | Primary text |
| `--text-muted` | `#9994cc` | Secondary/description text |
| `--text-dim` | `#554f80` | Footer, placeholders |
| `--gradient` | `linear-gradient(90deg, #ff6bff, #00e5ff)` | Accents, prices, CTA buttons, logo |

## Typography

- Font: `system-ui, sans-serif` (no new font imports — keeps it zero-dependency)
- Logo: gradient text, `font-weight: 900`, `letter-spacing: 0.04em`
- Headings: white, `font-weight: 900`
- Prices (`.price`): gradient text, `font-weight: 900`, `font-size: 1.1rem`
- Nav links: `#9994cc`, hover `#fff`

## Architecture

### Shared stylesheet: `theme.css`

A new `theme.css` file at the project root covers all cross-page rules. Every page gets `<link rel="stylesheet" href="theme.css">` added **after** the Pico CDN link.

`theme.css` overrides Pico defaults for:
- `body` — background, color
- `header nav`, `footer` — dark bg, border
- `[role="button"]`, `button` — gradient fill (primary) or neon border (outline)
- `article` (Pico card) — dark bg, border
- `kbd` — neon pink border + color
- `.price` — gradient text
- `.gradient-text` utility — reusable gradient text
- `a` — muted color, hover white
- `details.dropdown summary` — muted color
- `input`, `select`, `textarea` — dark bg, neon border on focus
- `small` (footer) — dim color

### Page-specific `<style>` blocks

Each page keeps its existing `<style>` block for layout rules (`.product-grid`, `.category-nav`, etc.). No layout rules move to `theme.css`.

## Pages Affected

All 12 HTML files: `index.html`, `hoodies.html`, `caps.html`, `socks.html`, `cart.html`, `checkout.html`, `news.html`, `faq.html`, `about.html`, `delivery.html`, `returns.html`, `contacts.html`.

Change per page:
1. Add `<link rel="stylesheet" href="theme.css">` after the Pico link
2. On `index.html` only: update hero section with neon badge, gradient headline, and gradient CTA button

## Key Component Details

**Nav logo:** `BTSTORE` in gradient text, weight 900.

**Primary button** (`[role="button"]`, `button`): gradient background, white text, no border.

**Outline button** (`[role="button"].outline`, `button.outline`): transparent background, `1.5px solid #ff6bff`, `color: #ff6bff`.

**Product card** (`article.product-card`): `background: #2a2845`, `border: 1px solid #3a3860`, `border-radius: 8px`.

**Size badges** (`kbd`): `border: 1px solid #ff6bff`, `color: #ff6bff`, dark background.

**Hero badge** (index.html only): small pill with `border: 1px solid #ff6bff`, `color: #ff6bff`, uppercase label above headline.

## Out of Scope

- No new pages
- No JavaScript changes
- No font imports
- No changes to data arrays or Alpine.js logic
- No layout/grid changes
