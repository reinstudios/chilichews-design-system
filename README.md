# Chili Chews Design System

## Brand Overview

Chili Chews is a DTC spicy candy brand — playful, confident, and unapologetically fun. The design language is warm, bold, and approachable. Think "your cool friend who also happens to sell the most addictive candy on earth."

**Live references:**
- Static site: https://chilichews-demo.vercel.app
- Product page: https://chilichews-demo.vercel.app/product.html
- Landing page: https://chilichews-lp.vercel.app

---

## Colors

### Brand Primaries

| Name | Hex | Usage |
|------|-----|-------|
| Forest | `#0f3b2b` | Primary brand color. Headers, buttons, text, nav, footer background. The "anchor" color. |
| Cream | `#f9f6f0` | Page background, card backgrounds, inverse text. Warm, not white. |
| Coral | `#e07a5f` | Accents, eyebrow labels, hover states, active flavor highlights. |
| Pink | `#e89bb6` | CTA buttons (primary action), playful accents, badges. |
| Gold | `#f0c355` | Star ratings, mango flavor background, warm highlights. |
| Amber | `#f4a261` | Secondary warm accent. |
| Teal | `#8ecbd4` | Avatar accents, cool contrast. |
| Purple | `#8e7cc3` | Avatar accents, secondary cool tone. |
| Lemon | `#eedb71` | Sour Buds flavor, bright accent. |
| Dark | `#231f20` | Body text, near-black. |
| White | `#ffffff` | Cards, inputs, overlays. |

### Semantic Colors

| Token | Value | Usage |
|-------|-------|-------|
| Background | `#f9f6f0` (cream) | All page backgrounds. Never pure white. |
| Text | `#231f20` (dark) | Primary body text. |
| Text Muted | `rgba(35, 31, 32, 0.8)` | Secondary text, descriptions. |
| Text Inverse | `#f9f6f0` (cream) | Text on dark backgrounds. |
| Border | `rgba(15, 59, 43, 0.1)` | Subtle dividers, card borders, input borders. |

### Flavor-Specific Colors (Product Backgrounds)

| Flavor | Background |
|--------|-----------|
| Mango | `#f5c542` |
| Watermelon | `#f472b6` |
| Strawberry | `#fb7185` |
| Peach | `#fcd5b5` |
| Sour Buds | `#a7f3d0` |
| Sour Worms | `#fde68a` |
| Gummy Bears | `#c4b5fd` |

---

## Typography

### Font Families

| Role | Font | Weights | Usage |
|------|------|---------|-------|
| Display | **Playfair Display** | 900 (Black) | Headings, hero text, section titles. Always uppercase. |
| Body | **Inter** | 500 (Medium), 700 (Bold), 900 (Black) | Everything else — body copy, buttons, labels, navigation. |

Google Fonts import:
```
https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700;900&family=Playfair+Display:wght@900&display=swap
```

### Type Scale (1.25 modular ratio)

| Token | Size | Pixels | Usage |
|-------|------|--------|-------|
| `text-xs` | 0.625rem | 10px | Badges, cart count |
| `text-sm` | 0.75rem | 12px | Captions, size labels |
| `text-base` | 0.9375rem | 15px | Body text, descriptions |
| `text-md` | 1rem | 16px | Default body, accordion headers |
| `text-lg` | 1.125rem | 18px | Large body, star ratings |
| `text-xl` | 1.25rem | 20px | Prices, emphasis |
| `text-2xl` | 1.875rem | 30px | Section headings (mobile) |
| `text-3xl` | 3rem | 48px | Section headings (desktop), product title |
| `text-4xl` | 3.75rem | 60px | Hero headings |
| `text-5xl` | 4.5rem | 72px | Large display text |
| `text-6xl` | 6.5rem | 104px | Marquee/statement text |

### Type Patterns

**Section Eyebrow:**
- Font: Inter
- Size: 11px
- Weight: 900 (Black)
- Transform: Uppercase
- Letter-spacing: 0.05em
- Color: Coral (`#e07a5f`)

**Section Heading:**
- Font: Playfair Display
- Size: `clamp(1.8rem, 4vw, 2.8rem)` (responsive)
- Weight: 900 (Black)
- Transform: Uppercase
- Letter-spacing: -1px
- Line-height: 1
- Color: Forest (`#0f3b2b`)

**Body Copy:**
- Font: Inter
- Size: 15px (`text-base`)
- Weight: 500 (Medium)
- Line-height: 1.7
- Color: Text Muted (`rgba(35, 31, 32, 0.8)`)

**Button Text:**
- Font: Inter
- Size: 14px
- Weight: 900 (Black)
- Transform: Uppercase
- Letter-spacing: 0.025em

**Navigation Links:**
- Font: Inter
- Size: 14px
- Weight: 700 (Bold)
- Letter-spacing: 0.025em
- Color: Dark (`#231f20`)
- Hover: Coral (`#e07a5f`)

---

## Spacing

Based on a 4px base unit:

| Token | Value | Pixels |
|-------|-------|--------|
| `space-1` | 0.25rem | 4px |
| `space-2` | 0.5rem | 8px |
| `space-3` | 0.75rem | 12px |
| `space-4` | 1rem | 16px |
| `space-5` | 1.25rem | 20px |
| `space-6` | 1.5rem | 24px |
| `space-8` | 2rem | 32px |
| `space-10` | 2.5rem | 40px |
| `space-12` | 3rem | 48px |
| `space-16` | 4rem | 64px |
| `space-20` | 5rem | 80px |
| `space-24` | 6rem | 96px |

**Common patterns:**
- Section padding: `space-24` (96px) vertical
- Card internal padding: `space-6` (24px)
- Element gaps: `space-3` to `space-6`
- Grid gap: `space-16` (64px) for left-right layouts
- Gutter (page edge): `space-8` (32px)

---

## Border Radius

| Token | Value | Pixels | Usage |
|-------|-------|--------|-------|
| `radius-sm` | 0.5rem | 8px | Small badges, inputs |
| `radius-md` | 1rem | 16px | Thumbnails, buttons, filter pills |
| `radius-lg` | 1.5rem | 24px | Cards, product images, founders photo |
| `radius-xl` | 2rem | 32px | Hero image, main product image |
| `radius-full` | 9999px | Pill | Buttons, flavor pills, announcement bar |

---

## Shadows

| Token | Value | Usage |
|-------|-------|-------|
| `shadow-xs` | `0px 1px 3px rgba(0,0,0,0.1)` | Subtle lift |
| `shadow-sm` | `0px 4px 20px -2px rgba(15,59,43,0.05)` | Cards, default state |
| `shadow-md` | `0px 10px 15px -3px rgba(0,0,0,0.1)` | Hover state, buttons |
| `shadow-lg` | `0px 10px 30px -5px rgba(15,59,43,0.08)` | Featured cards, hero |

**Rule:** Shadows use the forest green base (`15, 59, 43`) for a warm tint, never pure black.

---

## Layout

| Token | Value | Usage |
|-------|-------|-------|
| `container-max` | 1305px | Default content width |
| `container-narrow` | 1200px | Product pages, editorial content |
| `container-wide` | 1369px | Header, full-width sections |
| `gutter` | 32px (`space-8`) | Page edge padding |

### Grid Patterns

**Left-Right Editorial Split:**
```css
display: grid;
grid-template-columns: 1fr 1fr;
gap: var(--space-16); /* 64px */
align-items: center;
```
Stacks to single column below 768px.

**Product Card Grid:**
Horizontal scroll with `scroll-snap-type: x mandatory`. Card width: 280px.

**Review Grid:**
Two horizontal rows, auto-scrolling in opposite directions. Infinite loop via duplicated content.

---

## Components

### Buttons

**Primary (Pink CTA):**
```css
background: #e89bb6;
color: #0f3b2b;
border-radius: 9999px;
padding: 14px 28px;
font-weight: 900;
text-transform: uppercase;
```

**Outline:**
```css
background: transparent;
color: #0f3b2b;
border: 3px solid #0f3b2b;
border-radius: 9999px;
```
Hover fills with forest green, text goes cream.

**Dark (Add to Cart):**
```css
background: #0f3b2b;
color: #ffffff;
border-radius: 1.5rem;
padding: 14px 20px;
font-weight: 900;
text-transform: uppercase;
```

### Flavor Pill Buttons

```css
display: flex;
align-items: center;
gap: 6px;
padding: 6px 14px;
border: 2px solid rgba(15, 59, 43, 0.1);
border-radius: 9999px;
background: #ffffff;
```
Active state: forest green background, white text.
Each pill has an emoji + flavor name.

### Pack Size Buttons

```css
display: flex;
flex-direction: column;
align-items: center;
padding: 10px 8px;
border: 2px solid rgba(15, 59, 43, 0.1);
border-radius: 1rem;
```
3-column grid. Active: forest green fill. "Save More" / "Best Value" badges in coral.

### Cards (Review Cards)

```css
background: #ffffff;
border: 1px solid rgba(15, 59, 43, 0.1);
border-radius: 1rem;
padding: 20px;
```
No shadows. Star rating in gold. Author avatar is a colored circle with first initial.

### Accordion

```css
border-bottom: 1px solid rgba(15, 59, 43, 0.1);
```
Uses `<details>` element. Header: uppercase, bold, forest green. Chevron rotates 180deg on open.

---

## Animations & Transitions

| Pattern | Duration | Easing |
|---------|----------|--------|
| Hover states | 150ms | ease |
| Color/bg transitions | 200ms | `cubic-bezier(0.32, 0.72, 0, 1)` |
| Layout transitions | 300ms | `cubic-bezier(0.16, 1, 0.3, 1)` |
| Scroll reveals | 700ms | `cubic-bezier(0.16, 1, 0.3, 1)` |

**Scroll reveal (fade-in):**
```css
.fade-in {
  opacity: 0;
  transform: translateY(24px);
  transition: opacity 0.7s, transform 0.7s;
}
.fade-in.is-visible {
  opacity: 1;
  transform: translateY(0);
}
```

**Live feed pop-in:**
```css
opacity: 0 → 1;
transform: translateY(8px) scale(0.96) → translateY(0) scale(1);
transition: 0.4s cubic-bezier(0.16, 1, 0.3, 1);
```

**Infinite scroll (retailer bar, reviews):**
```css
@keyframes scroll { 0% { transform: translateX(0); } 100% { transform: translateX(-50%); } }
```
Content duplicated for seamless loop.

---

## Iconography

All icons are inline SVGs with:
- `stroke="currentColor"` (inherits text color)
- `stroke-width="2"` (consistent weight)
- `fill="none"` (outline style)
- Sizes: 12px (nav chevrons), 16px (accordion), 20px (header icons), 24px (mobile menu)

No icon library — all custom SVG paths.

---

## Header Pattern

**Desktop:** Logo (48x48 left) | Nav links (center) | Search + Cart + "ORDER NOW" button (right)
**Mobile:** Hamburger (left) | Logo (center) | Cart (right) — 3-column CSS grid `48px 1fr 48px`

Sticky with backdrop blur: `backdrop-filter: blur(12px); background: rgba(249, 246, 240, 0.95);`

---

## Announcement Bar

Dark green (`#0f3b2b`) background, cream text. Auto-scrolling marquee with CSS `@keyframes`. Messages separated by `·` or displayed as rotating items.

---

## Section Pattern (Left-Right Editorial)

Every editorial section follows this structure:
1. **Eyebrow** — 11px uppercase coral label
2. **Heading** — Playfair Display, responsive clamp size
3. **Body** — 15px Inter, muted color, 1.7 line-height
4. **Supporting element** — bullets, heat meter, image, etc.

Image side: rounded corners (24px), contained within the grid column.

---

## Brand Voice (for copy generation)

- **Confident but not cocky** — "Regular candy could never." not "We're the best candy ever."
- **Funny but not try-hard** — "Your friend who says 'water is spicy' could eat these." not forced jokes.
- **Direct** — Short sentences. No corporate speak. Talk like a text to a friend.
- **Emoji-forward** — Use emojis naturally in UI elements (flavor pills, trust badges, notifications).
- **Self-aware** — "(LOL, like they'll last)" in a product description is on-brand.

**Words we use:** Addictive, obsessed, insane, fire, legendary, vibes, chef's kiss
**Words we don't use:** Premium, artisanal, handcrafted, curated, bespoke

---

## File Structure

```
css/
  design-system.css    — Tokens, reset, utilities
  components.css       — Homepage components (header, hero, cards, reviews, TikTok, footer)
  product.css          — Product page (PDP, flavor picker, accordions, below-fold sections)

assets/
  hero-rollercoaster.jpg
  founders.png
  lifestyle-chili.jpg
  comp-chart.png
  candy images/        — Mango, Peach, Strawberry, Watermelon anatomy shots
```

---

## CSS Custom Properties (full reference)

```css
/* Colors */
--color-forest: #0f3b2b;
--color-cream: #f9f6f0;
--color-coral: #e07a5f;
--color-pink: #e89bb6;
--color-gold: #f0c355;
--color-amber: #f4a261;
--color-teal: #8ecbd4;
--color-purple: #8e7cc3;
--color-lemon: #eedb71;
--color-dark: #231f20;
--color-white: #ffffff;

/* Typography */
--font-display: 'Playfair Display', Georgia, serif;
--font-body: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
--weight-medium: 500;
--weight-bold: 700;
--weight-black: 900;

/* Spacing */
--space-1: 0.25rem;
--space-2: 0.5rem;
--space-3: 0.75rem;
--space-4: 1rem;
--space-5: 1.25rem;
--space-6: 1.5rem;
--space-8: 2rem;
--space-10: 2.5rem;
--space-12: 3rem;
--space-16: 4rem;
--space-20: 5rem;
--space-24: 6rem;

/* Radius */
--radius-sm: 0.5rem;
--radius-md: 1rem;
--radius-lg: 1.5rem;
--radius-xl: 2rem;
--radius-full: 9999px;

/* Layout */
--container-max: 1305px;
--container-narrow: 1200px;
--gutter: 2rem;
```
