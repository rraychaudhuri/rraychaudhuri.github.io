---
name: gh-pages
description: Build, validate, and deploy pages for this GitHub Pages site. Use when creating new pages, updating layouts, adding styles, or checking accessibility and HTML validity.
---

# GitHub Pages Skill

## Creating a New Page

1. Create the HTML file with the full boilerplate:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Page Title — Rajat Raychaudhuri</title>
  <meta name="description" content="Brief description of the page">
  <link rel="stylesheet" href="/styles/main.css">
</head>
<body>
  <header>
    <nav><a href="/">Home</a></nav>
  </header>
  <main>
    <!-- Page content -->
  </main>
  <footer>
    <p>&copy; Rajat Raychaudhuri</p>
  </footer>
</body>
</html>
```

2. Link the new page from `index.html` or relevant navigation.
3. Validate the HTML (see below).

## Validation

Check HTML syntax:

```bash
# Ensure no broken links or missing assets
grep -rn 'href="' *.html | grep -v 'http' | while read line; do
  file=$(echo "$line" | sed 's/:.*//')
  link=$(echo "$line" | grep -oP 'href="\K[^"]+')
  if [ ! -f ".${link}" ] && [ "$link" != "#" ] && [[ ! "$link" =~ ^mailto: ]]; then
    echo "BROKEN: $file -> $link"
  fi
done
```

## Accessibility Checklist

- All images have descriptive `alt` attributes
- Color contrast ratio ≥ 4.5:1 for normal text
- Interactive elements are keyboard-accessible
- Page has a single `<h1>` and logical heading hierarchy
- Forms have associated `<label>` elements
- Skip-to-content link for keyboard users

## Local Preview

```bash
python3 -m http.server 8000
# Then open http://localhost:8000
```

## Style Guidelines

- Use CSS custom properties for theming:
  ```css
  :root {
    --color-primary: #1a1a2e;
    --color-accent: #e94560;
    --color-bg: #ffffff;
    --color-text: #1a1a2e;
    --font-body: system-ui, -apple-system, sans-serif;
    --font-mono: 'Fira Code', monospace;
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --color-bg: #0f0f23;
      --color-text: #e0e0e0;
    }
  }
  ```
- Mobile-first responsive design
- Use `rem`/`em` for font sizes, not `px`
