# Design Documentation

## Philosophy

The portfolio is built around a single guiding principle: **clarity through contrast**. A BI analyst's job is to make complex data readable at a glance — the design should demonstrate that instinct before the visitor reads a single word.

The visual language combines:
- A **deep dark base** that recedes and lets content breathe
- A **vibrant violet** accent that signals energy and technical confidence
- A **warm gold** accent that conveys achievement and precision
- **Soft off-white** text to reduce eye strain on dark backgrounds

---

## Color System

### Palette

| Token | Hex | Role |
|---|---|---|
| `--dark` | `#111318` | Page background, base surface |
| `--dark-2` | `#1A1D25` | Secondary surface (avatar bg) |
| `--dark-3` | `#252934` | Tertiary surface |
| `--purple` | `#B550F8` | Primary accent — CTAs, active states, gradients |
| `--purple-light` | `#CB7BFA` | Lighter violet — hover states, tags, gradient end |
| `--purple-dark` | `#8A30D0` | Darker violet — depth |
| `--cyan` | `#C6A15B` | Secondary accent — labels, dates, result highlights |
| `--cyan-light` | `#D4B577` | Lighter gold — soft bars, secondary data |
| `--white` | `#F5F7FA` | Body text — softer than pure white |
| `--border-dark` | `rgba(245,247,250,0.08)` | Subtle dividers on dark surfaces |

### Contrast Ratios (WCAG 2.1)

| Foreground | Background | Ratio | Level |
|---|---|---|---|
| `#F5F7FA` | `#111318` | ~16:1 | AAA |
| `#CB7BFA` | `#111318` | ~6.5:1 | AA |
| `#C6A15B` | `#111318` | ~5.8:1 | AA |
| `rgba(255,255,255,.68)` | `#111318` | ~8.2:1 | AAA |

### Usage Rules

- **Never** use `--purple` as a text color on white — insufficient contrast
- **Always** pair `--cyan` (gold) as a complementary accent, never as the dominant color
- Semitransparent overlays use `rgba(181,80,248,...)` and `rgba(198,161,91,...)` derived from the base accents
- Section background tints stay at or below **4% opacity** to avoid visual noise

### Gradients

```css
/* Primary gradient — hero name, dividers, buttons, timeline */
linear-gradient(135deg, var(--purple-light), var(--cyan))

/* Subtle section tint */
rgba(181,80,248, .03)

/* Glow shadow */
0 8px 32px rgba(181,80,248, 0.3)
```

---

## Typography

### Font Pairing

| Role | Family | Weights | Source |
|---|---|---|---|
| Headings (`--ff-head`) | Space Grotesk | 300, 400, 500, 600, 700 | Google Fonts |
| Body (`--ff-body`) | DM Sans | 300–700, italic | Google Fonts |

**Why this pairing:** Space Grotesk has a slightly geometric, technical character that fits the BI/data context without feeling cold. DM Sans is highly readable at small sizes and complements the heading contrast.

### Type Scale

| Element | Size | Weight | Notes |
|---|---|---|---|
| Hero name | `clamp(3rem, 7vw, 5.75rem)` | 700 | Letter-by-letter animation |
| Section title | `clamp(2rem, 4vw, 3rem)` | 700 | |
| Contact headline | `clamp(2rem, 5vw, 3.25rem)` | 700 | |
| Hero role | `clamp(.9rem, 2.2vw, 1.2rem)` | 500 | Uppercase, letter-spacing |
| Hero headline | `clamp(1.2rem, 2.8vw, 1.75rem)` | 500 | |
| Body paragraph | `0.97rem` | 400 | Line-height 1.8 |
| Card body | `0.855rem` | 400 | Line-height 1.65 |
| Label / badge | `0.72rem` | 600 | Uppercase, tracked |

---

## Spacing & Layout

### Container

```css
max-width: 1180px;
padding: 0 2rem;   /* 1.25rem on mobile */
```

### Section Padding

```css
padding: 7rem 0;   /* 5rem on mobile (<768px) */
```

### Border Radius Scale

| Token | Value | Used for |
|---|---|---|
| `--r` | `12px` | Tags, small cards, icons |
| `--r-lg` | `20px` | Project cards, skill cards, timeline card |
| `--r-xl` | `32px` | Navbar, avatar, large pill buttons |

---

## Component Design Patterns

### Navbar

- Fixed floating pill, `top: 1rem`, `16px` horizontal gap from viewport edges
- `backdrop-filter: blur(22px)` — glassmorphism effect
- Active link highlighted with `rgba(181,80,248, .22)` background
- CTA button uses primary gradient
- On scroll: background opacity increases to `0.94`

### Cards (Skills, Projects, Education, Differentials)

All cards share a base pattern:
```css
background: rgba(255,255,255, .04);
border: 1px solid rgba(255,255,255, .07);
border-radius: var(--r-lg);
transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
```
On hover: border shifts to violet, `translateY(-4px)`, soft glow shadow.

### Buttons

| Variant | Style |
|---|---|
| `.btn-primary` | Violet→gold gradient fill, purple glow shadow |
| `.btn-ghost` | Semi-transparent bg, white border, blur |

### Tags / Chips

- Project tags: `rgba(181,80,248, .14)` bg + `rgba(181,80,248, .3)` border
- Cyan/gold variant: `rgba(198,161,91, .12)` bg
- Timeline chips: `rgba(181,80,248, .12)` bg with hover darkening

### Avatar Frame

- `conic-gradient` border with rotating animation (7s linear infinite)
- Float animation (6s ease-in-out, 14px vertical travel)
- Floating info cards with `cardPulse` glow animation

---

## Animation System

### Principles

1. **Purposeful** — every animation communicates state or guides attention
2. **Smooth** — `cubic-bezier(0.4, 0, 0.2, 1)` for most transitions (Material easing)
3. **Respectful** — all animations disabled via `prefers-reduced-motion`
4. **Performant** — only `transform` and `opacity` on animated elements (no layout thrashing)

### Animation Inventory

| Animation | Element | Duration | Trigger |
|---|---|---|---|
| `charSlideUp` | Hero name letters | 0.85s | Page load, staggered 60ms/char |
| `fadeUp` | Hero role, headline, CTA | 1.2s | Page load, delayed |
| `scrollPulse` | Scroll hint line | 1.6s | Continuous |
| `spin` | Avatar conic border | 7s | Continuous |
| `floatAvatar` | Avatar image | 6s | On section visible |
| `cardPulse` | Floating info cards | 4s | Continuous |
| Scroll reveal | All `.reveal` elements | 0.65s | IntersectionObserver |
| Skill bar fill | `.bar-fill` | 1.2s | IntersectionObserver (50% threshold) |
| `tlRing` (×2) | Timeline dot rings | 2.6s | Continuous, offset 1.3s |
| `liveBlink` | Active badge dot | 1.5s | Continuous |
| `tl-line` grow | Timeline vertical line | 1.8s | IntersectionObserver |
| Bullet cascade | `.tl-li` items | 0.45s each | IntersectionObserver, 130ms stagger |
| Canvas lines | Hero background | RAF | Continuous scroll |

### Canvas Background

5 animated chart lines scroll horizontally at different speeds (0.5–1.4 px/frame):
- 2 filled area charts (violet + gold)
- 3 line charts (violet variants)
- Each line generated from a seeded pseudo-random number for deterministic, smooth shapes

---

## Responsive Design

### Breakpoints

| Breakpoint | Behavior |
|---|---|
| `> 960px` | Projects grid: 3 columns |
| `≤ 960px` | Projects grid: 1 column, max 460px centered |
| `≤ 840px` | About grid: stacked (1 column) |
| `≤ 768px` | Mobile nav (hamburger), reduced section padding, single-column education/differentials |

### Mobile Nav

- Hamburger button appears at `≤ 768px`
- Links expand as full-width overlay list below navbar
- Links close the menu on click
- `aria-expanded` updated for screen readers

---

## Accessibility

- All sections use `aria-labelledby` pointing to their heading
- Decorative elements marked `aria-hidden="true"`
- Interactive elements have descriptive `aria-label`
- Skill bars use `role="progressbar"` with `aria-valuenow/min/max`
- `prefers-reduced-motion` query disables all animations
- Navigation uses `role="navigation"` and `aria-label`
- Color is never the sole indicator of meaning
- Focus states visible via browser defaults (not overridden)
