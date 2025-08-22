# Tacitworks Website — Eleventy scaffold

This repo is a minimal Eleventy (11ty) static site configured for Cloudflare Pages with a single source of truth for brand tokens and assets.

## Quick start

1. Prereqs: Node 18+
2. Install deps: \`npm install\`
3. Develop: \`npm run dev\` then open http://localhost:8080
4. Build: \`npm run build\` (outputs to \`_site\`)

## Edit brand tokens and assets (single source of truth)

All brand tokens and hero references live in:
- \`src/_data/site.json\`: site title, tagline, colors, font stack, hero image, nav.

Colors and fonts are injected as CSS variables in the HTML head and consumed by \`src/assets/styles.css\`. Change the values in \`site.json\` to rebrand globally.

Example:
\`\`\`json
{
  "colors": {
    "primary": "#3450FF",
    "accent": "#00B894",
    "bg": "#0F1020",
    "text": "#F5F7FF"
  },
  "hero": {
    "image": "/assets/hero.svg",
    "alt": "New hero description"
  }
}
\`\`\`

## Content

Pages are Markdown in \`src/\`. The base template is \`src/_includes/layouts/base.njk\`.

## Cloudflare Pages

- Build command: \`npm run build\`
- Output directory: \`_site\`
- Node version: 18+ (set in Project Settings if needed)
- Connect this repo to Cloudflare Pages; it will auto-deploy on pushes.

## Notes

- System font stack includes \`-apple-system\` for excellent typography on Apple devices.
- We can add a blog, collections, or a CMS later without changing the design tokens approach.
