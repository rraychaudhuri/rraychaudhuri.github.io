# Project: rraychaudhuri.github.io

Personal GitHub Pages site for Rajat Raychaudhuri.

## Stack

- Static HTML/CSS/JS (no build step)
- Hosted on GitHub Pages from the `main` branch
- No framework — vanilla web technologies

## Structure

```
/                   # Repository root
├── index.html      # Main entry point / homepage
├── AGENTS.md       # This file — project context for pi
├── .pi/            # Pi agent configuration
│   └── skills/     # Project-specific skills
└── assets/         # Static assets (images, fonts, etc.) — create as needed
```

## Conventions

- Keep the site lightweight — avoid unnecessary dependencies
- Use semantic HTML5 elements (`<header>`, `<main>`, `<section>`, `<footer>`, etc.)
- Prefer modern CSS (flexbox, grid, custom properties) over frameworks
- Ensure pages are responsive and accessible (WCAG 2.1 AA)
- Use `rel="noopener noreferrer"` on external links with `target="_blank"`
- Optimize images before committing (prefer WebP/AVIF with fallbacks)
- Test in both light and dark color schemes (`prefers-color-scheme`)

## Deployment

Push to `main` branch → GitHub Pages auto-deploys. No CI/CD pipeline needed.
The site is served at `https://rraychaudhuri.github.io/`.

## Common Tasks

- **Preview locally:** `python3 -m http.server 8000` or any static file server
- **Add a new page:** Create an HTML file at root or in a subdirectory, link from `index.html`
- **Add styles:** Use `<style>` in HTML or create a `styles/` directory for external CSS
