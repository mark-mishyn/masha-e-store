# BTStore — Project Overview

Ukrainian-language static storefront. No build step, no framework, no server — open any HTML file directly in a browser.

## Tech Stack

- **Pico.css v2** (CDN) — utility-free semantic CSS. Use `<article>`, `<details>`, `<kbd>`, `role="button"` etc. as Pico expects.
- **Alpine.js v3** (CDN, `defer`) — reactivity. Always load Alpine *after* any `<script>` blocks that define data.
- **No bundler, no npm.** Don't introduce build tooling.

## File Map

| File | Purpose |
|---|---|
| `index.html` | Homepage — hero + 3 category cards, no Alpine data |
| `hoodies.html` | Category page — hoodie products |
| `caps.html` | Category page — cap products |
| `socks.html` | Category page — sock products |
| `cart.html` | Pre-filled cart with remove + total |
| `checkout.html` | Order form — delivery/payment radios, confirmation state |
| `news.html` | News grid |
| `faq.html` | FAQ accordion — categories with Q&A items |
| `about.html` | Static info page |
| `delivery.html` | Static info page |
| `returns.html` | Static info page |
| `contacts.html` | Static contact page |

## Alpine.js Data Pattern

Data arrays live in a plain `<script>` block **before** the Alpine CDN tag, as module-level `const`s. The `x-data` attribute references them by name using shorthand:

```html
<!-- data block -->
<script>
  const products = [
    { id: 1, name: '...', price: 890, ... },
    ...
  ]
</script>
<script src="alpinejs cdn" defer></script>

<!-- element -->
<main x-data="{ products }">
```

**Exceptions:**
- `cart.html` — `x-data` keeps the computed `get total()` getter and `remove(id)` method inline; only `cartItems` array is a separate `const`.
- `checkout.html` — no large array; all state (`delivery`, `payment`, `submitted`) stays inline in `x-data`.

## Navigation Structure

Every page shares the same nav snippet. Do not add new nav items without updating all 12 files.

```
BTStore (logo → index.html)
├── Каталог (dropdown)
│   ├── Худі → hoodies.html
│   ├── Кепки → caps.html
│   └── Шкарпетки → socks.html
├── Новини → news.html
├── Інфо (dropdown)
│   ├── Про нас → about.html
│   ├── Доставка → delivery.html
│   ├── Повернення → returns.html
│   ├── Часті питання → faq.html
│   └── Контакти → contacts.html
└── 🛒 Корзина → cart.html
```

Nav uses Pico's `<details class="dropdown">` for the two dropdowns — no JS needed.

## Product Data Shape

**Hoodies / Caps / Socks** — `x-data="{ products }"`, iterated with `x-for="product in products"`:
```js
// hoodies
{ id, name, price, description, image, sizes: ['S','M','L','XL'] }
// caps
{ id, name, price, description, image, colors: ['Чорний', 'Білий'] }
// socks
{ id, name, price, description, image, pack: 'Упаковка: 3 пари' }
```

**Cart items** — `const cartItems`, referenced as `items: cartItems` in `x-data`:
```js
{ id, name, size, qty, price, image }
```

**News posts** — `const posts`, `x-data="{ posts }"`:
```js
{ id, title, date, tag, excerpt, image }
```

**FAQ** — `const faqs`, `x-data="{ faqs }"`:
```js
{ category: 'string', items: [{ q, a }, ...] }
```

## Images

All product/news images use `https://picsum.photos/seed/<slug>/<w>/<h>` so they're deterministic and need no local assets. Category images in `index.html` use seeds `hoodiemain`, `capmain`, `sockmain`.

## Styles

Page-specific styles live in a `<style>` block in `<head>` — no separate CSS file. Common patterns used across category pages:
- `.product-grid` — `repeat(auto-fit, minmax(240px, 1fr))` grid
- `.product-card img` — fixed height 220px, `object-fit: cover`
- `.category-nav` — flex row for prev/next category links
- `.price` — bold 1.2rem

## Language

All UI text is in Ukrainian. Keep it that way for any additions.
