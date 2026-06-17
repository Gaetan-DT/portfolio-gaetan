# Portfolio — Gaëtan De Toffoli

## Project

Static one-page developer portfolio. No framework, no build step, no dependencies.

## Tech stack

- HTML5 / CSS3 / Vanilla JS
- Single `index.html` + `style.css` + `script.js`
- No npm, no bundler, no ES modules
- Must work by opening `index.html` directly in a browser
- Deployable as-is on Cloudflare Pages

## File structure

```
/assets/
/assets/cv.pdf
index.html
style.css
script.js
CLAUDE.md
```

## Pages / Sections

Single scrollable page with the following sections in order:

| Section | Purpose |
|---|---|
| Navbar | Fixed top navigation with anchor links to each section + dark/light toggle |
| Hero | Introduction, name, title, location, primary CTA links |
| Projects | Showcase of personal and professional projects (cards) |
| Stack | Visual overview of technical skills |
| About | Short personal bio |
| Contact | Email and LinkedIn links, CV PDF download |

## Constraints

- Dark mode by default, light/dark toggle in the navbar
- Responsive: mobile, tablet, desktop
- External dependencies allowed: one Google Font via CDN only
- Images in `/assets/` — use SVG placeholders if real images are missing
- No modal, no carousel, no parallax, no heavy animations
- Scroll fade-in animations are fine (CSS or minimal JS)

## SEO

### Required (must be included in index.html)

- `<html lang="fr">` on the root element
- Unique `<title>` tag: "Gaëtan De Toffoli — Développeur Android"
- `<meta name="description">` : short description of the portfolio (1-2 sentences, under 160 chars)
- Single `<h1>` in the Hero section only — all other section titles use `<h2>`
- `alt` attribute on every `<img>` element
- Semantic HTML structure: `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`
- `<link rel="canonical" href="https://gaetan.detoffoli.fr">` in `<head>`

### Open Graph (for LinkedIn/social sharing)

```html
<meta property="og:title" content="Gaëtan De Toffoli — Développeur Android">
<meta property="og:description" content="...">
<meta property="og:type" content="website">
<meta property="og:url" content="https://gaetan.detoffoli.fr">
```

### Structured data (JSON-LD in <head>)

```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Gaëtan De Toffoli",
  "jobTitle": "Développeur Android",
  "url": "https://gaetan.detoffoli.fr",
  "email": "gaetandetoffoli@gmail.com",
  "address": { "@type": "PostalAddress", "addressLocality": "Lyon", "addressCountry": "FR" }
}
```

### robots.txt (create at root)

```
User-agent: *
Allow: /
```

## CSS conventions

- Vanilla CSS only — no utility-first, no BEM
- All theme variables (colors, typography, spacing) defined in `:root`
- Light/dark mode handled via a `data-theme` attribute on `<html>` toggled by JS