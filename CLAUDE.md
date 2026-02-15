# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Marketing website for **Planiter**, a free offline iOS trip planning app. Hosted on GitHub Pages at www.planiter.app.

## Tech Stack

Pure static site — HTML5, CSS3, no JavaScript frameworks, no build tools, no package manager. Zero dependencies.

## Development

No build or install step. Open HTML files directly in a browser or use any static file server:

```
python3 -m http.server 8000
```

No linting, testing, or CI/CD pipeline exists.

## Deployment

GitHub Pages deploys automatically from the `main` branch. The custom domain is configured via the `CNAME` file.

## Architecture

- **index.html** — Main landing page with hero section, feature grid, and App Store CTA
- **support.html** — Feedback form (embedded Google Forms iframe)
- **privacy-policy.html** / **privacy-policy-it.html** — Privacy policies in English and Italian
- All CSS is inline (embedded `<style>` tags in each HTML file)
- Assets (images, SVG) live in the repo root

## Key Conventions

- Apple-inspired minimal aesthetic using the system font stack
- Responsive design with a 768px breakpoint (mobile-first)
- Consistent styling is duplicated across HTML files (no shared CSS file)
- Multi-language support: English (default) and Italian for privacy policy
- SEO meta tags and Open Graph / Twitter Card tags are set in index.html
