---
name: landing-page
description: >
  Create high-converting, responsive landing pages with modern HTML, CSS, and minimal JavaScript.
  Use this skill whenever the user asks to build a landing page, sales page, marketing page,
  product launch page, lead capture page, splash page, coming soon page, or any promotional
  one-page website. This skill covers layout architecture, component sections, responsive design,
  conversion optimization, accessibility, and performance best practices.
---

# Landing Page Builder

A skill for creating beautiful, high-converting landing pages.

## When to use this skill

Use this skill when building:
- Product or service landing pages
- SaaS marketing pages
- Lead generation / signup pages
- Coming soon / launch teaser pages
- Portfolio showcase pages
- Event or webinar registration pages
- App download or waitlist pages

## Output structure

Always create a single self-contained HTML file unless the user requests otherwise. The file should include:

```
index.html          # Complete landing page (HTML + CSS + inline JS)
```

For multi-page projects or when the user requests separation, create:
```
index.html          # Main HTML structure
styles.css          # All styles
scripts.js          # JavaScript (optional, keep minimal)
```

## Required sections

Include these sections in order, skipping any the user says they don't need:

1. **Navigation** — Sticky header with logo, nav links, CTA button, mobile hamburger menu
2. **Hero** — Headline, subheadline, primary CTA, optional hero image/illustration
3. **Social Proof** — Logos of customers/partners, testimonials, trust badges, or stats
4. **Features/Benefits** — Grid or list of key features with icons and descriptions
5. **How It Works** — 3-step or numbered process explaining the value flow
6. **Testimonials** — Quote cards with avatar, name, role, and company
7. **Pricing (optional)** — Tiered cards with feature comparison, highlighted recommended plan
8. **FAQ** — Accordion-style common questions
9. **CTA Section** — Final call-to-action with urgency or value reminder
10. **Footer** — Links, copyright, social icons

## Design principles

### Typography
- Use a **single sans-serif font family** (Inter, Poppins, or system fonts) unless the user specifies otherwise
- **Headings**: bold, large (2.5rem–4rem for hero, 1.5rem–2rem for sections)
- **Body**: 1rem–1.125rem, comfortable line-height (1.6–1.8)
- **Max width**: 65–75 characters per line for readability

### Colors
- Pick a **primary**, **secondary**, and **accent** color from the user's brand or suggest a modern palette
- Use a **neutral scale** for backgrounds and text (dark text on light bg or vice versa)
- **CTAs** must use the accent color with high contrast against their background
- Provide CSS custom properties in `:root` for easy theming

### Spacing
- Use a **consistent 8px grid** system
- Section padding: 5rem–8rem vertical
- Max content width: 1100px–1200px, centered with auto margins
- Gutters: 1.5rem–2rem on mobile, 2rem–3rem on desktop

### Responsive breakpoints
```
Mobile:   < 640px
Tablet:   640px – 1024px
Desktop:  > 1024px
```

Use `min-width` for mobile-first media queries.

## Conversion best practices

- **One primary CTA per section** — make it visually dominant
- **Clear value proposition** in the hero headline (answer "what's in it for me?")
- **Social proof** above the fold or immediately after features
- **Scarcity/urgency** in CTA copy where appropriate ("Get started free", "Limited spots")
- **Minimize form fields** — only ask for what's essential
- **Mobile-first** — the majority of landing page traffic is mobile

## Accessibility requirements

- All images must have descriptive `alt` text
- Use semantic HTML (`<header>`, `<main>`, `<section>`, `<nav>`, `<footer>`)
- Heading hierarchy must be logical (h1 → h2 → h3)
- Color contrast ratio must be at least 4.5:1 for normal text
- All interactive elements must be keyboard-accessible
- Include `focus-visible` outlines
- Use `prefers-reduced-motion` for animations

## Performance guidelines

- **No external dependencies** unless the user explicitly requests a framework
- Inline critical CSS in `<head>`, defer non-critical styles
- Defer JavaScript with `defer` or place before `</body>`
- Optimize images: use `<picture>` with WebP/AVIF, specify dimensions to prevent CLS
- Minimal DOM — avoid unnecessary wrapper divs
- Use CSS `scroll-behavior: smooth` for anchor links

## Animation guidelines

Use CSS animations sparingly and meaningfully:

```css
/* Subtle entrance animations */
.fade-in {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}
.fade-in.visible {
  opacity: 1;
  transform: translateY(0);
}
```

- Animate on scroll using Intersection Observer (small JS snippet)
- Keep animations under 600ms
- Respect `prefers-reduced-motion`

## Example section structure

```html
<section class="hero">
  <div class="container">
    <h1>Headline That Converts</h1>
    <p class="subheadline">Supporting text that explains the value proposition clearly.</p>
    <div class="hero-cta">
      <a href="#" class="btn btn-primary">Get Started Free</a>
      <a href="#" class="btn btn-secondary">Learn More</a>
    </div>
  </div>
</section>
```

## After building

After creating the landing page, ask the user:
- Does the layout match what you envisioned?
- Any sections to add, remove, or reorder?
- Do you want to adjust colors, fonts, or spacing?
- Should I add any specific animations or interactions?
- Do you need this integrated with a form backend (e.g., Formspree, Netlify Forms)?
