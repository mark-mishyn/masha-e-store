# Y2K Neon Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Apply a unified Neon/Y2K dark-purple theme with pink-to-cyan gradient accents across all 12 HTML pages.

**Architecture:** Create a single `theme.css` that overrides Pico CSS v2 variables and adds neon-specific rules. Each page gets `data-theme="dark"` on `<html>` (to activate Pico's dark mode base) plus a `<link>` to `theme.css`. The index.html hero gets minor markup additions for the neon badge and gradient headline.

**Tech Stack:** Static HTML, Pico CSS v2 (CDN), Alpine.js v3 (CDN). No build step. Open files directly in browser to verify.

---

## File Map

| Action | File | Change |
|---|---|---|
| Create | `theme.css` | Full Y2K neon stylesheet |
| Modify | `index.html` | Add link+data-theme; update hero markup |
| Modify | `hoodies.html` | Add link+data-theme |
| Modify | `caps.html` | Add link+data-theme |
| Modify | `socks.html` | Add link+data-theme |
| Modify | `cart.html` | Add link+data-theme |
| Modify | `checkout.html` | Add link+data-theme |
| Modify | `news.html` | Add link+data-theme |
| Modify | `faq.html` | Add link+data-theme |
| Modify | `about.html` | Add link+data-theme |
| Modify | `delivery.html` | Add link+data-theme |
| Modify | `returns.html` | Add link+data-theme |
| Modify | `contacts.html` | Add link+data-theme |

---

## Task 1: Create `theme.css`

**Files:**
- Create: `theme.css`

- [ ] **Step 1: Create the file**

Create `/Users/mark/projects/masha-site/theme.css` with this exact content:

```css
/* BTStore — Y2K Neon Theme
   Load after Pico CSS. Requires data-theme="dark" on <html>. */

[data-theme="dark"] {
  --pico-background-color: #1c1a2e;
  --pico-card-background-color: #2a2845;
  --pico-card-sectioning-background-color: #2a2845;
  --pico-color: #ffffff;
  --pico-muted-color: #9994cc;
  --pico-h1-color: #ffffff;
  --pico-h2-color: #ffffff;
  --pico-h3-color: #ffffff;
  --pico-h4-color: #ffffff;
  --pico-h5-color: #ffffff;
  --pico-h6-color: #ffffff;
  --pico-primary: #ff6bff;
  --pico-primary-background: #ff6bff;
  --pico-primary-hover-background: #e555e5;
  --pico-primary-focus: rgba(255, 107, 255, 0.3);
  --pico-primary-inverse: #ffffff;
  --pico-border-color: #3a3860;
  --pico-card-border-color: #3a3860;
  --pico-muted-border-color: #3a3860;
  --pico-form-element-background-color: #2a2845;
  --pico-form-element-selected-background-color: #3a3860;
  --pico-form-element-border-color: #3a3860;
  --pico-form-element-color: #ffffff;
  --pico-form-element-placeholder-color: #9994cc;
  --pico-form-element-active-border-color: #ff6bff;
  --pico-form-element-focus-color: rgba(255, 107, 255, 0.25);
  --pico-table-border-color: #3a3860;
  --pico-table-row-stripped-background-color: rgba(255, 107, 255, 0.04);
}

/* Header & Footer */
header.container,
body > header {
  background: #13112a;
  border-bottom: 1px solid #3a3860;
}

footer.container,
body > footer {
  background: #13112a;
  border-top: 1px solid #3a3860;
}

footer small,
footer a {
  color: #554f80;
}

/* Logo — gradient text */
header nav a strong {
  background: linear-gradient(90deg, #ff6bff, #00e5ff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-size: 1.1rem;
  letter-spacing: 0.04em;
}

/* Primary buttons — gradient fill */
[role="button"]:not(.outline):not(.secondary):not(.contrast),
button:not(.outline):not(.secondary):not(.contrast):not([type="reset"]) {
  background: linear-gradient(90deg, #ff6bff, #00e5ff);
  border-color: transparent;
  color: #ffffff;
  font-weight: 700;
}

[role="button"]:not(.outline):not(.secondary):not(.contrast):hover,
button:not(.outline):not(.secondary):not(.contrast):not([type="reset"]):hover {
  background: linear-gradient(90deg, #e555e5, #00cadf);
  border-color: transparent;
}

/* Outline buttons — neon border */
[role="button"].outline,
button.outline,
a[role="button"].outline {
  background: transparent;
  border: 1.5px solid #ff6bff;
  color: #ff6bff;
}

[role="button"].outline:hover,
button.outline:hover,
a[role="button"].outline:hover {
  background: rgba(255, 107, 255, 0.1);
  color: #ff6bff;
}

/* Price — gradient text */
.price {
  background: linear-gradient(90deg, #ff6bff, #00e5ff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-weight: 900;
}

/* Size badges */
kbd {
  background: #2a2845;
  border: 1px solid #ff6bff;
  color: #ff6bff;
}

/* Category cards on homepage */
.category-card {
  background: #2a2845;
  border: 1px solid #3a3860;
  border-radius: 8px;
  padding: 1rem;
}

/* Gradient text utility */
.gradient-text {
  background: linear-gradient(90deg, #ff6bff, #00e5ff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

/* Hero neon badge */
.neon-badge {
  display: inline-block;
  border: 1px solid #ff6bff;
  color: #ff6bff;
  font-size: 0.7rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  padding: 0.25rem 0.8rem;
  margin-bottom: 1rem;
  border-radius: 3px;
}
```

- [ ] **Step 2: Verify file exists**

Run: `ls -la /Users/mark/projects/masha-site/theme.css`  
Expected: file listed, ~2–3 KB

- [ ] **Step 3: Commit**

```bash
git add theme.css
git commit -m "Add Y2K neon theme stylesheet"
```

---

## Task 2: Apply theme to all 12 pages

**Files:**
- Modify: `index.html`, `hoodies.html`, `caps.html`, `socks.html`, `cart.html`, `checkout.html`, `news.html`, `faq.html`, `about.html`, `delivery.html`, `returns.html`, `contacts.html`

Two changes per file:
1. `<html lang="uk">` → `<html lang="uk" data-theme="dark">`
2. After the Pico `<link>` tag, add: `<link rel="stylesheet" href="theme.css">`

- [ ] **Step 1: Apply to all 12 files**

For **each** of the 12 files, make these two edits:

**Change 1** — `<html>` tag (same in all files):
```html
<!-- Before -->
<html lang="uk">
<!-- After -->
<html lang="uk" data-theme="dark">
```

**Change 2** — after the Pico CDN link (same in all files):
```html
<!-- Before -->
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css">
<!-- After -->
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css">
  <link rel="stylesheet" href="theme.css">
```

- [ ] **Step 2: Verify all 12 files were updated**

Run:
```bash
grep -l 'data-theme="dark"' *.html | wc -l
```
Expected output: `12`

Run:
```bash
grep -l 'href="theme.css"' *.html | wc -l
```
Expected output: `12`

- [ ] **Step 3: Open `hoodies.html` in browser and verify**

Open `file:///Users/mark/projects/masha-site/hoodies.html` in a browser.

Check:
- Page background is dark purple (`#1c1a2e`) ✓
- Nav background is darker (`#13112a`) with a subtle border ✓
- "BTStore" logo text has pink-to-cyan gradient ✓
- Product cards have dark card background with border ✓
- Prices show gradient text ✓
- Size `<kbd>` badges have neon pink border ✓
- "Додати в корзину" button has gradient fill ✓
- "Перейти до Кепок →" outline button has neon pink border ✓

- [ ] **Step 4: Open `cart.html` and verify**

Open `file:///Users/mark/projects/masha-site/cart.html` in a browser.

Check:
- "Оформити замовлення" button has gradient fill ✓
- "Продовжити покупки" outline button has neon pink border ✓
- Row borders visible against dark background ✓

- [ ] **Step 5: Open `checkout.html` and verify**

Open `file:///Users/mark/projects/masha-site/checkout.html` in a browser.

Check:
- Form inputs have dark background, light text, neon focus border ✓
- Radio buttons work visually ✓

- [ ] **Step 6: Commit**

```bash
git add index.html hoodies.html caps.html socks.html cart.html checkout.html news.html faq.html about.html delivery.html returns.html contacts.html
git commit -m "Apply Y2K dark theme to all pages"
```

---

## Task 3: Update `index.html` hero section

**Files:**
- Modify: `index.html`

Add a neon badge above the headline and wrap the second line in `.gradient-text`.

- [ ] **Step 1: Update the hero section markup**

In `index.html`, replace the `<section class="hero">` block:

```html
<!-- Before -->
    <section class="hero">
      <h1>Ласкаво просимо до BTStore</h1>
      <p>Стильний одяг та аксесуари для міського життя. Худі, кепки, шкарпетки — все, що потрібно для твого образу.</p>
      <a href="hoodies.html" role="button">Переглянути каталог</a>
    </section>
```

```html
<!-- After -->
    <section class="hero">
      <div class="neon-badge">Новий сезон 2026</div>
      <h1>Стиль для тих, <span class="gradient-text">хто в темі</span></h1>
      <p>Худі, кепки, шкарпетки — все для твого образу.</p>
      <a href="hoodies.html" role="button">Переглянути каталог</a>
    </section>
```

- [ ] **Step 2: Open `index.html` in browser and verify**

Open `file:///Users/mark/projects/masha-site/index.html` in a browser.

Check:
- Small neon pill badge "НОВИЙ СЕЗОН 2026" appears above the headline ✓
- Headline reads "Стиль для тих," on first line, "хто в темі" in gradient on second ✓
- "Переглянути каталог" CTA button has gradient fill ✓
- Category cards have dark card background with border ✓
- "Дивитись" outline buttons have neon pink border ✓

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "Update hero section with neon badge and gradient headline"
```

---

## Task 4: Cross-page verification pass

- [ ] **Step 1: Check remaining pages in browser**

Open each of these and confirm dark purple background + neon accents are visible:
- `file:///Users/mark/projects/masha-site/faq.html` — accordion `<details>` readable on dark bg
- `file:///Users/mark/projects/masha-site/news.html` — news grid cards dark
- `file:///Users/mark/projects/masha-site/about.html` — static text readable
- `file:///Users/mark/projects/masha-site/contacts.html` — form inputs dark-styled

- [ ] **Step 2: Fix any visual regressions**

If a page has hard-to-read text or a broken layout, add targeted fixes to that page's `<style>` block. Common issues to look for:
- Light-colored inline styles that override the dark theme (e.g., `style="color: #333"`)
- A specific element still appearing with a white background (add `background: #2a2845` to its rule)

- [ ] **Step 3: Final commit**

```bash
git add -p
git commit -m "Fix visual regressions from Y2K theme pass"
```

Only run this step if there were fixes in Step 2. Skip if nothing changed.
