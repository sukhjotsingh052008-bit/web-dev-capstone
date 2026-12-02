# Fashionista – Responsive E-commerce Store UI

**Theme:** E-commerce Store UI (Web Dev I – Lab Assignment 5, Capstone)
**Tech:** HTML5 + CSS3 only (Flexbox & Grid). No JavaScript, no frameworks.

A fully responsive, static fashion-store interface with a product listing, filter sidebar, product detail layout and add-to-cart UI.

## Sections implemented

| Section | Description |
|---|---|
| Header / Nav | Skip link, brand, primary nav with dropdown, search form, cart/account icons, login button, CSS-only hamburger menu on mobile |
| Hero banner | Full-width banner with title, tagline and "Shop Now" CTA, fade-slide + slow-zoom keyframe animations |
| Flash sale strip | Coloured announcement bar with a countdown-style timer |
| Filter sidebar (`<aside>`) | Category, price and colour checkboxes with Apply / Clear buttons (visual only) |
| Categories | Men / Women / Accessories cards |
| Product grid | 8 product cards (CSS Grid) with image, badge, rating, price and Add to Cart button, plus sort dropdown and pagination |
| Product detail | CSS-only image gallery with thumbnails, colour swatches, size selector, quantity, add-to-cart and wishlist buttons |
| Testimonials | 3 customer review cards |
| Newsletter | Email form with `<label>`, `required` and placeholder |
| Footer | Account / Help / Policies link columns, SVG social icons, copyright |

## Breakpoints & layout techniques

| Breakpoint | What changes |
|---|---|
| `≥ 1440px` | Larger root font-size and wider container |
| `≤ 1024px` | Narrower sidebar, footer becomes 2 columns |
| `≤ 768px` (tablet) | Header stacks, hamburger menu appears, sidebar moves above products, grids become 2 columns / single column |
| `≤ 600px` | Smaller category cards and headings |
| `≤ 480px` (small phones) | Product grid becomes a single column |

- **Flexbox:** header, nav, buttons, forms, footer alignment.
- **CSS Grid:** shop layout (sidebar + content), category cards, product grid (`auto-fill, minmax`), product detail, reviews, footer.
- **CSS variables** in `:root` for colours, fonts, spacing, radius and shadows.
- **Relative units** (`rem`, `%`, `clamp()`), `transition: all 0.25s ease` hover effects, and `@keyframes` animations.
- **Semantic HTML:** `header`, `nav`, `main`, `section`, `article`, `aside`, `figure`, `footer`.
- **Accessibility:** skip link, meaningful `alt` text, `aria-label`s, labelled form fields, visible focus styles, reduced-motion support.

## Project structure

```
index.html
style.css
README.md
images/        (SVG product, category, hero and avatar images)
```

## How to run

1. Download or clone this repository.
2. Open `index.html` in any modern browser (double-click it). No build step or server needed.
3. Resize the browser window (or use DevTools device mode) to see the responsive layout.

**GitHub Pages (optional):** push the repo, then go to *Settings → Pages*, choose the `main` branch and root folder, and open the generated link.

Live link: _add your GitHub Pages URL here_

## Screenshots

Add `screenshot-desktop.png` and `screenshot-mobile.png` to the repo root (optional).

## Author

_Your Name_ – Lab Assignment 5
