# New Energy Shell — Cloudflare Workers Static Assets

This project serves a static website using Cloudflare Workers Static Assets.

## Structure
- `public/index.html` — homepage
- `public/styles.css` — styles
- `public/script.js` — browser interactions
- `wrangler.jsonc` — Cloudflare deployment configuration

## Cloudflare Workers Builds
- Build command: leave blank
- Deploy command: `npx wrangler deploy`
- Preview command: leave blank if optional

Cloudflare reads `wrangler.jsonc` and serves the files in `public/` as static assets.
