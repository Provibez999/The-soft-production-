# SOFT International Studios — website

Cinematic video production, Abuja, Nigeria. A static site: no build step, just open the files.

## Pages
- `index.html` — home (opener, featured film, moving reels, About, Contact us, footer)
- `portfolio.html` — the films, SOFT Gallery
- `about.html` — about the studio and Meet the Team
- `events.html` — Events & Classes (NOCTICS and the classes)
- `work.html` — Work With Us (what we capture)

## Media
Everything lives in `public/` (videos, previews, posters, photos, logo).

## Contact
WhatsApp 09047428114 · Instagram @deemrsoft · TikTok (links are in each page's footer and the "Let's Work Together" popup).

## Publishing
Hosted on Cloudflare (Workers static assets, project `the-soft-production`) and connected to GitHub: every push to `main` publishes automatically. Config: `wrangler.jsonc`, `.assetsignore`, `_headers`.
Live address: https://softinternationalstudios.com.ng (also www). Backup address: https://the-soft-production.apexinitiative001.workers.dev
