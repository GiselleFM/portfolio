# Code Documentation

## Architecture Overview

The portfolio is a **zero-dependency single-page application** — one `index.html` file containing markup, styles, and scripts. No build step, no package manager, no framework.

```
index.html
├── <head>
│   ├── Meta tags (charset, viewport, SEO description)
│   ├── Google Fonts preconnect + stylesheet
│   └── <style> — all CSS (~300 lines)
├── <body>
│   ├── <nav class="navbar">
│   ├── <section#home> — Hero
│   ├── <section#about>
│   ├── <section#skills>
│   ├── <section#projects>
│   ├── <section#experience>
│   ├── <section#education>
│   ├── <section#differentials>
│   ├── <section#contact>
│   ├── <footer>
│   └── <script> — all JavaScript (~110 lines)
```

**Why no framework?** A personal portfolio has zero state management needs and near-zero interactivity beyond scroll effects. Shipping vanilla HTML means instant load, no hydration, no bundle, and no dependency rot.

---

## CSS Architecture

### Custom Properties (Design Tokens)

All design values are declared in `:root` and consumed via `var()` throughout. Never hardcode a color or radius inline unless it belongs to a specific one-off component.

```css
:root {
  /* Surfaces */
  --dark:    #111318;
  --dark-2:  #1A1D25;
  --dark-3:  #252934;

  /* Accents */
  --purple:       #B550F8;
  --purple-light: #CB7BFA;
  --purple-dark:  #8A30D0;
  --cyan:         #C6A15B;
  --cyan-light:   #D4B577;

  /* Text & Borders */
  --white:       #F5F7FA;
  --border-dark: rgba(245,247,250,0.08);

  /* Typography */
  --ff-head: 'Space Grotesk', sans-serif;
  --ff-body: 'DM Sans', sans-serif;

  /* Shadows */
  --shadow-purple: 0 8px 32px rgba(181,80,248,0.3);

  /* Shape */
  --r:    12px;
  --r-lg: 20px;
  --r-xl: 32px;

  /* Motion */
  --ease: all 0.3s cubic-bezier(0.4,0,0.2,1);
}
```

### Naming Conventions

| Pattern | Example | Meaning |
|---|---|---|
| Block | `.skill-card` | Component root |
| Element | `.skill-head`, `.skill-ico` | Child of block |
| Modifier | `.tag-cyan`, `.soft`, `.clickable` | Variant |
| State | `.scrolled`, `.open`, `.active`, `.visible` | JS-toggled state |
| Section prefix | `.tl-*`, `.proj-*`, `.edu-*` | Scoped to a section |

### CSS Section Order

```
1. :root variables
2. Reset & base (*, html, body, a, ul)
3. Scrollbar
4. Typography utilities (.label, .section-title, .gradient-text)
5. Layout utilities (.container, .section, .divider)
6. Tag & Button components
7. Navbar
8. Hero
9. About
10. Skills
11. Projects
12. Experience (base + enhanced)
13. Education
14. Differentials
15. Contact
16. Footer
17. Scroll Reveal utilities
18. Responsive media queries
19. prefers-reduced-motion
```

---

## JavaScript Modules

All scripts are inline in a single `<script>` block at the end of `<body>`. Each functional block is separated by a comment header.

### 1. Navbar — Scroll State

```js
window.addEventListener('scroll', () =>
  navbar.classList.toggle('scrolled', window.scrollY > 60),
  { passive: true }
);
```
Adds `.scrolled` class when page scrolls past 60px, which increases navbar background opacity.

### 2. Navbar — Mobile Menu

```js
hamburger.addEventListener('click', () => {
  const open = navLinks.classList.toggle('open');
  hamburger.setAttribute('aria-expanded', open);
});
```
Toggles `.open` on the nav list and syncs `aria-expanded` on the hamburger button. All nav links also close the menu on click.

### 3. Navbar — Active Link Highlighting

```js
window.addEventListener('scroll', () => {
  let cur = '';
  sections.forEach(s => { if (window.scrollY >= s.offsetTop - 160) cur = s.id; });
  navAs.forEach(a => a.classList.toggle('active', a.getAttribute('href') === '#' + cur));
}, { passive: true });
```
Determines the current section by comparing scroll position to each section's `offsetTop`. Updates `.active` class on the matching nav link.

### 4. Scroll Reveal

```js
const ro = new IntersectionObserver(
  entries => entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible'); }),
  { threshold: 0.1, rootMargin: '0px 0px -48px 0px' }
);
document.querySelectorAll('.reveal').forEach(el => ro.observe(el));
```
Any element with class `.reveal` starts at `opacity:0; transform:translateY(26px)` and transitions to visible when it enters the viewport. Delay classes (`.delay-1` through `.delay-4`) stagger siblings.

### 5. Skill Bar Animation

```js
const bo = new IntersectionObserver(
  entries => entries.forEach(e => {
    if (e.isIntersecting) { e.target.style.width = e.target.dataset.w + '%'; bo.unobserve(e.target); }
  }),
  { threshold: 0.5 }
);
document.querySelectorAll('.bar-fill').forEach(b => bo.observe(b));
```
Each `.bar-fill` element stores its target width in `data-w`. The observer sets `style.width` when the bar is 50% visible, triggering the CSS `transition: width 1.2s`. `bo.unobserve` prevents re-triggering.

### 6. Timeline Line Animation

```js
new IntersectionObserver(
  ([e]) => { if (e.isIntersecting) tlLine.classList.add('tl-anim'); },
  { threshold: 0.05 }
).observe(tlLine);
```
Adds `.tl-anim` to the timeline line element, which triggers `transform: scaleY(1)` — the line grows from top to bottom over 1.8s.

### 7. Timeline Bullet Cascade

```js
new IntersectionObserver(([e]) => {
  if (e.isIntersecting) {
    tlItem.querySelectorAll('.tl-li').forEach((li, i) => {
      setTimeout(() => li.classList.add('tl-vis'), 350 + i * 130);
    });
  }
}, { threshold: 0.15 }).observe(tlItem);
```
When the timeline item enters the viewport, each `.tl-li` bullet gets `.tl-vis` added with a 130ms stagger between them (starting at 350ms). This creates the cascading slide-in effect.

### 8. Hero Name Letter Animation

```js
'Giselle Freitas'.split('').forEach((ch, i) => {
  if (ch === ' ') {
    // append a <span class="char-space">
  } else {
    // wrap each char in <span class="char-wrap"><span class="char">
    inner.style.animationDelay = (0.2 + i * 0.06) + 's';
  }
});
```
The hero `<h1>` starts empty. Characters are injected as wrapped spans. The `.char` element uses `charSlideUp` keyframe (translateY 110% → 0) with a 60ms delay per character. Spaces become fixed-width spacer spans.

### 9. Hero Canvas — Animated Chart Lines

```js
const LINES = [
  { seed, n, trend, color, alpha, speed, yMid, span, fill },
  ...
];
```

Each line is defined by:

| Property | Type | Description |
|---|---|---|
| `seed` | number | Seed for the pseudo-random number generator |
| `n` | number | Number of data points |
| `trend` | -1/0/1 | Directional bias (up/flat/down) |
| `color` | hex | Line/fill color |
| `alpha` | float | Global opacity |
| `speed` | float | Horizontal scroll speed (px/frame) |
| `yMid` | float | Vertical center position (0–1) |
| `span` | float | Vertical spread amplitude |
| `fill` | bool | Whether to render a gradient fill beneath the line |

The `rng(seed)` function is a deterministic LCG (Linear Congruential Generator), ensuring the same line shapes on every load without storing data.

On each `requestAnimationFrame`, each line's `offset` decreases by its speed. When the offset exceeds `-W` (canvas width), it resets — creating a seamless infinite scroll. Each line is drawn three times (rep -1, 0, 1) to fill the canvas width at all times.

---

## Performance Considerations

- **No layout thrashing:** All animations use `transform` and `opacity` only — fully compositor-accelerated
- **Passive event listeners:** Both `scroll` handlers use `{ passive: true }`
- **IntersectionObserver over scroll listeners:** Skill bars and scroll reveals use IO, not scroll events
- **Font display:** Google Fonts loaded with `display=swap` (implicit via the link URL)
- **Canvas RAF loop:** Runs continuously but only calls `clearRect` + path draws — no DOM access inside the loop
- **Single HTTP document:** No JS bundles to parse, no framework runtime, no hydration cost

## Browser Support

| Browser | Support |
|---|---|
| Chrome 90+ | Full |
| Firefox 88+ | Full |
| Safari 14+ | Full (`backdrop-filter` supported) |
| Edge 90+ | Full |
| IE 11 | Not supported (uses CSS custom properties, IntersectionObserver, canvas) |

## File Size

| Asset | Approx. Size |
|---|---|
| `index.html` | ~65 KB |
| `assests/perfil.jpeg` | varies |
| `assests/dashboard.jpeg` | varies |
| `assests/sql.png` | varies |
| `assests/python.jpeg` | varies |
| Google Fonts (cached) | ~30 KB |

Total first-load (no cache): under 200 KB excluding images.
