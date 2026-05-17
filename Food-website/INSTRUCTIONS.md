# Project Build Checklist

Complete this before starting the website build.

## 1. Brand Assets (CRITICAL)

### Colors
- [ ] Primary brand color (used in buttons, accents)
- [ ] Secondary brand color (optional, for variety)
- [ ] Background override (default: #0A0A0A, or brand-specific)

### Typography
- [ ] Font choices for headings (or use default Cormorant Garamond)
- [ ] Font choices for body text (or use default DM Sans)

### Media Files
- [ ] Hero section video (1920x1080 MP4, 10-20s loop) → `/public/video/hero.mp4`
- [ ] Logo (SVG) → `/public/assets/logo.svg`
- [ ] Logo light variant (SVG) → `/public/assets/logo-light.svg`
- [ ] Section images/dishes (square PNGs, 400x400px, transparent background) → `/public/dishes/`

---

## 2. Content Copy

### Hero Section
- [ ] Main headline (2-3 words, e.g., "Rameshwaram Cafe")
- [ ] Subline/tagline (1-2 sentences)
- [ ] CTA button text (e.g., "Explore Menu", "Book Now")

### Menu Section (if applicable)
- [ ] Item names (8 items)
- [ ] Short taglines (2-4 words each)
- [ ] Descriptions (30-50 words each)
- [ ] Tags/ingredients (3-4 tags per item)
- [ ] Labels ("Signature", "New", "Chef's Pick", etc.)

### About Section
- [ ] Panel titles (3-6 panels)
- [ ] Panel content (3-4 paragraphs per panel, 100-150 words)
- [ ] Optional quotes for visual callouts

### Timeline Section
- [ ] Founding year
- [ ] Major milestones (events, years, descriptions)
- [ ] Chronological order

### Testimonials
- [ ] Customer quotes (5-8, 40-60 words each)
- [ ] Names and roles/locations
- [ ] Optional portrait images (300x300px)

### Footer
- [ ] Address
- [ ] Contact email
- [ ] Phone number
- [ ] Social media links
- [ ] Copyright text

---

## 3. Technical Setup

### Environment
- [ ] Node.js 18+ installed
- [ ] npm or pnpm available
- [ ] Git initialized (for version control)

### Dependencies
```bash
npm install
```
Installs: Next.js, React, Framer Motion, GSAP, Tailwind CSS, Lenis

### Local Development
```bash
npm run dev
```
Starts dev server at `http://localhost:3000`

---

## 4. File Structure Pre-Checks

Before coding, ensure:
- [ ] `/public/video/` folder exists (for hero video)
- [ ] `/public/dishes/` folder exists (for menu images)
- [ ] `/public/assets/` folder exists (for logos)
- [ ] `components/sections/` folder structure in place

---

## 5. Animation Customization

### Default Animations Included
1. **Hero:** Staggered text reveal (GSAP timeline)
2. **Menu:** Floating dish + orbital carousel (Framer Motion)
3. **About:** Horizontal scroll parallax (GSAP ScrollTrigger)
4. **Timeline:** Scroll-driven reveal (GSAP)
5. **Testimonials:** Stacked cards with fade (Framer Motion)

### To Customize
Refer to `CLAUDE.md` **Animation Patterns** section for:
- Duration adjustments (faster/slower)
- Easing changes (snappier/smooth)
- Motion ranges (larger/smaller movements)
- Transform origins (pivot points)

---

## 6. Responsive Design

All sections auto-scale to:
- **Desktop:** 1920px+ (80px padding, full layouts)
- **Tablet:** 768px-1024px (22px padding, adjusted layouts)
- **Mobile:** <768px (18px padding, single column)

No additional media queries needed—use defaults in `globals.css`.

---

## 7. Color Scheme (Update in globals.css)

Replace these in the `@theme` block:

```css
--color-black: #0A0A0A           /* background */
--color-surface: #111111         /* cards */
--color-border: #2A2A2A          /* dividers */
--color-cream: #F5F0E8           /* text */
--color-muted: #A09080           /* secondary text */
--color-gold: #C8A97E            /* accents */

/* Add brand colors */
--color-primary: #YOUR_COLOR_1
--color-secondary: #YOUR_COLOR_2
```

Then reference in components: `background: 'var(--color-primary)'`

---

## 8. Testing Checklist

Before launch:

### Functionality
- [ ] All sections load without errors
- [ ] Smooth scrolling works (Lenis)
- [ ] Menu carousel rotates correctly
- [ ] All animations play smoothly
- [ ] Buttons link correctly
- [ ] Forms submit (if applicable)

### Responsive
- [ ] Desktop view (1920px)
- [ ] Tablet view (768px)
- [ ] Mobile view (375px)
- [ ] No overflow on mobile
- [ ] Images load properly at all sizes

### Performance
- [ ] Hero video autoplay works
- [ ] Images lazy-load
- [ ] No console errors
- [ ] Lighthouse score >80

### SEO
- [ ] Meta tags in `layout.tsx`
- [ ] Page title set
- [ ] Favicon added
- [ ] Open Graph tags (if social sharing needed)

---

## 9. Deployment Prep

### Build
```bash
npm run build
npm run start
```

### Before Deploying
- [ ] Environment variables set (if any)
- [ ] All assets optimized (images compressed, video encoded)
- [ ] No console warnings
- [ ] Tested on staging/preview

---

## 10. Optional Enhancements

- [ ] Add Google Analytics
- [ ] Set up contact form backend
- [ ] Add newsletter signup
- [ ] Implement dark/light mode toggle
- [ ] Add animations to scroll-on-view sections
- [ ] Create blog section (if needed)

---

## Quick Reference: Content File Locations

```
BRAND COLORS → globals.css (@theme block)
COPY/TEXT → individual component files (e.g., Hero.tsx, ServingTable.tsx)
IMAGES → public/dishes/, public/assets/
VIDEOS → public/video/
LAYOUTS → components/sections/
STYLES → globals.css (variables), component inline styles
ANIMATIONS → Framer Motion (components) + GSAP (advanced effects)
```

---

## Support

For animation customization, refer to `CLAUDE.md` → **Animation Patterns** section.
For structure/layout questions, check `CLAUDE.md` → **Project Structure**.
For content placeholders, see `CLAUDE.md` → **Content Placeholders**.
