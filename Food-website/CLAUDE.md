# Website Build Instructions

## Tech Stack
- **Framework:** Next.js 16 (App Router)
- **Styling:** Tailwind CSS + CSS-in-JS
- **Animations:** Framer Motion + GSAP
- **Images:** Next.js Image component
- **Video:** HTML5 video for backgrounds
- **Fonts:** Google Fonts (Cormorant Garamond, DM Sans)

---

## Project Structure
```
app/
├── layout.tsx          (root layout, font imports)
├── page.tsx            (main entry, imports all sections)
├── globals.css         (theme vars, responsive breakpoints)

components/
├── Navbar.tsx
├── SmoothScroll.tsx    (Lenis scroll library)
├── sections/
│   ├── Hero.tsx
│   ├── ServingTable.tsx (interactive menu carousel)
│   ├── About.tsx
│   ├── Awards.tsx
│   ├── Timeline.tsx
│   ├── Testimonials.tsx
│   └── Footer.tsx

public/
├── video/              {VIDEOS_FOLDER}
├── dishes/             {DISH_IMAGES_FOLDER}
└── assets/             {LOGOS_IMAGES_FOLDER}
```

---

## Color & Typography Theme

### Colors (Update in globals.css @theme block)
```
--color-black: #0A0A0A           (background)
--color-surface: #111111         (elevated surfaces)
--color-elevated: #1C1C1C        (cards)
--color-border: #2A2A2A          (dividers)
--color-cream: #F5F0E8           (primary text)
--color-muted: #A09080           (secondary text)
--color-gold: #C8A97E            (accents)
--color-primary: {BRAND_COLOR_1} (hero, cta)
--color-secondary: {BRAND_COLOR_2}
```

### Typography
- **Display (H0):** 96px, Cormorant (serif), letter-spacing -0.02em
- **H1:** 64px, Cormorant, letter-spacing -0.015em
- **H2:** 48px, Cormorant, letter-spacing -0.01em
- **H3:** 20px, DM Sans, letter-spacing 0.12em
- **Body:** 15px, DM Sans, line-height 1.8
- **Eyebrow:** 11px, DM Sans, letter-spacing 0.12em, uppercase

---

## Section Animations

### PROMPT TEMPLATE FOR CLAUDE
Use this prompt when creating similar animated sections:

```
Create a [{SECTION_NAME}] section with these specs:

ANIMATION TYPE: {CHOOSE_ONE: floating-dish | parallax-scroll | stagger-reveal | orbit-carousel}

Layout: {LAYOUT_DESCRIPTION}
Content: {CONTENT_ITEMS}
Interaction: {INTERACTION_TYPE}

STYLING:
- Background: #0A0A0A
- Text: #F5F0E8 (primary), #A09080 (secondary), #C8A97E (accents)
- Fonts: Cormorant Garamond (headings), DM Sans (body)

ANIMATIONS REQUIRED:
1. {ANIMATION_1_DESCRIPTION}
2. {ANIMATION_2_DESCRIPTION}
3. {ANIMATION_3_DESCRIPTION}

Use Framer Motion for element transitions and GSAP for continuous effects.
Responsive: desktop (80px padding), tablet/mobile (22px padding).
```

---

## Animation Patterns

### 1. Floating Dish Motion (Menu Section)
**Files:** `ServingTable.tsx`
**Pattern:** Orbital carousel with floating center element

```javascript
// Main dish floating motion
animate={{
  y: [0, -10, 0],              // subtle vertical bob
  rotate: [-1.2, 1.2, -1.2],   // gentle rotation
  scale: [1, 1.015, 1],        // breathing scale
}}
transition={{
  duration: 4.5,               // slow, meditative
  repeat: Infinity,
  ease: 'easeInOut',
}}
transformOrigin: '50% 55%'     // pivot from plate center
```

**When to use:** Interactive carousels, product showcases, menu displays
**Customization points:**
- `y` values: adjust bob height (e.g., `[0, -15, 0]` for larger motion)
- `rotate`: change spin intensity (e.g., `[-2, 2, -2]` for more rotation)
- `duration`: slower (5-6s) for calm, faster (3-4s) for energy
- `transformOrigin`: adjust pivot point for different object shapes

**Accompanying effects:**
- Orbital ring rotation: `gsap.to(ringRef, { rotation: angle, duration: 0.8, ease: 'power2.inOut' })`
- Glow pulse: `radial-gradient(ellipse 70% 60%, rgba(..., 0.15) 0%, transparent 70%)`
- Particle system (podi): `createPodi(x, y)` on mouse move

---

### 2. GSAP Stagger Reveal (Hero Section)
**Files:** `Hero.tsx`
**Pattern:** Sequential text entrance animations

```javascript
const tl = gsap.timeline({ defaults: { ease: 'power2.out' } })

tl.fromTo(eyebrowRef, { opacity: 0, y: 8 }, { opacity: 1, y: 0, duration: 0.8 }, 0.3)
  .fromTo(line1Ref, { opacity: 0, y: 30 }, { opacity: 1, y: 0, duration: 1.0 }, 0.5)
  .fromTo(line2Ref, { opacity: 0, y: 30 }, { opacity: 1, y: 0, duration: 1.0 }, 0.65)
  .fromTo(sublineRef, { opacity: 0 }, { opacity: 1, duration: 0.8 }, 0.85)
  .fromTo(ctaRef, { opacity: 0, y: 8 }, { opacity: 1, y: 0, duration: 0.7 }, 1.0)
```

**When to use:** Page load, section intros, hero content
**Customization points:**
- Delay (4th param): 0.3, 0.5, 0.65 = stagger timing (reduce for faster, increase for slower)
- Duration: 0.8-1.0s typical (shorter = snappier, longer = cinematic)
- Y distance: 8-30px (smaller = subtle, larger = dramatic)
- Ease: `power2.out` (natural), `power3.out` (snappier), `sine.out` (smooth)

**Continuous effect example:**
```javascript
gsap.to(dotRef, {
  rotation: 360,
  duration: 8,
  repeat: -1,
  ease: 'none',
  transformOrigin: '50% 50%',
})
```

---

### 3. Parallax + Horizontal Scroll (About Section)
**Files:** `About.tsx`
**Pattern:** Scroll-driven horizontal panel navigation

```javascript
gsap.to(trackRef, {
  x: -1000 * (panelCount - 1),
  scrollTrigger: {
    trigger: aboutScroll,
    start: 'top top',
    end: 'bottom bottom',
    scrub: 1,
    pin: true,
  },
})
```

**When to use:** Multi-panel stories, timelines, before/after comparisons
**Customization points:**
- `x` value: `-1000 * (panelCount - 1)` = depends on number of panels
- `scrub: 1` (smooth linked scroll), `scrub: 0.5` (snappier), `scrub: 2` (laggy for effect)
- `duration`: use with `ScrollTrigger` instead

---

### 4. Framer Motion Stagger + AnimatePresence (Content Swap)
**Files:** `ServingTable.tsx` (text updates)
**Pattern:** Staggered child animations with exit animations

```javascript
const textContainer: Variants = {
  hidden: { opacity: 0, y: 50 },
  show: {
    opacity: 1,
    y: 0,
    transition: {
      duration: 0.65,
      ease: [0.22, 1, 0.36, 1],     // custom ease
      staggerChildren: 0.08,        // delay between children
      delayChildren: 0.15,          // delay before first child
    },
  },
  exit: { opacity: 0, y: -30, transition: { duration: 0.35 } },
}

const textItem: Variants = {
  hidden: { opacity: 0, y: 28 },
  show: { opacity: 1, y: 0, transition: { duration: 0.55, ease: [0.22, 1, 0.36, 1] } },
}

// Usage
<AnimatePresence mode="wait">
  <motion.div key={state} variants={textContainer} initial="hidden" animate="show" exit="exit">
    <motion.div variants={textItem}>{content}</motion.div>
  </motion.div>
</AnimatePresence>
```

**When to use:** Content switching, list animations, form submissions
**Customization points:**
- `staggerChildren`: 0.08 (tight), 0.15 (spacious), 0.25+ (dramatic)
- `delayChildren`: onset delay for visual impact
- `mode="wait"`: waits for exit before entering (smooth), `"sync"` (simultaneous)

---

## Responsive Breakpoints

All sections use:
```css
@media (max-width: 768px) {
  padding: 22px;          /* reduced from 80px */
  /* restructure layout */
}

@media (max-width: 480px) {
  /* further compression */
}
```

Key responsive patterns:
- Desktop: 80px side padding, full multi-column layouts
- Tablet (768px): 22px padding, stacked layouts, reduced font sizes
- Mobile (480px): 18-22px padding, single column, touch-friendly targets

---

## Content Placeholders

### Hero Section
```
{HERO_HEADLINE}        — Main title (2-3 words, 96px Cormorant)
{HERO_SUBLINE}        — Tagline (1-2 sentences, DM Sans 15px)
{HERO_CTA_TEXT}       — Button text ("Explore", "Book Now", etc.)
{HERO_VIDEO}          — Background video path (/video/hero.mp4)
```

### Menu/Serving Section
```
dishes = [
  {
    id: '01',
    file: '{DISH_IMAGE}',       — 400x400px PNG
    name: '{DISH_NAME}',
    tagline: '{SHORT_PHRASE}',  — 2-4 words
    description: '{COPY}',      — 30-50 words
    tags: ['{TAG1}', '{TAG2}'],
    label: '{LABEL}',           — "Signature", "New", etc.
    accentColor: '{HEX}',       — dish-specific color
    glowColor: 'rgba(..., 0.15)',
  },
  // ...8 dishes total
]
```

### About Section (Multi-panel)
```
panels = [
  {
    title: '{PANEL_TITLE}',
    image: '{IMAGE_PATH}',
    content: '{TEXT_CONTENT}',
    blockquote: '{OPTIONAL_QUOTE}',
  },
  // ...typically 4-6 panels
]
```

### Timeline Section
```
events = [
  {
    year: '{YYYY}',
    title: '{EVENT_TITLE}',
    description: '{DESCRIPTION}',
    icon: '{OPTIONAL_ICON}',
  },
  // ...chronological order
]
```

### Testimonials
```
testimonials = [
  {
    text: '{QUOTE}',            — 40-60 words
    author: '{NAME}',
    role: '{TITLE/LOCATION}',
    image: '{PORTRAIT_PATH}',   — optional
  },
  // ...5-8 testimonials
]
```

---

## Common Easing Functions

```javascript
// GSAP
ease: 'power2.out'    // natural, recommended default
ease: 'power3.out'    // snappier, more energy
ease: 'sine.out'      // smooth, elegant
ease: 'back.out'      // bouncy, playful

// Framer Motion (cubic-bezier)
ease: [0.22, 1, 0.36, 1]  // custom smooth (used in menu)
```

---

## Media Assets Needed

```
public/
├── video/
│   └── hero.mp4           (1920x1080 or wider, 10-20s loop)
├── dishes/
│   ├── dish-1.png         (square, 400x400px, transparent background)
│   ├── dish-2.png
│   └── ... (8 total)
└── assets/
    ├── logo.svg
    ├── logo-light.svg
    └── ... (footer images, award logos, etc.)
```

---

## Setup Commands

```bash
npm install
npm run dev           # Starts dev server
npm run build        # Production build
npm run lint         # TypeScript + ESLint
```

---

## Key Libraries & Versions

Update in `package.json`:
```json
{
  "dependencies": {
    "next": "^16.0",
    "react": "^19.0",
    "framer-motion": "^11.0",
    "gsap": "^3.12",
    "tailwindcss": "^4.0",
    "lenis": "^1.1" (smooth scroll)
  }
}
```

---

## Deployment Notes

- Build output → `.next/` (optimized by Next.js)
- Image optimization automatic via `next/image`
- Font loading via Google Fonts in `app/layout.tsx`
- Video delivery: CDN preferred for `.mp4` files
- Prefetch queries in Hero section (priority images)
