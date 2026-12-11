# Alan Tansey Architecture

Website for Alan Tansey Architecture, served at architecture.alantansey.com as a Cloudflare Worker (static assets, see wrangler.jsonc).

- `index.html` — the whole site (pages are hash views: #work, #services, #studio, #contact, and one per project)
- `img/` — project images, each at 800, 1600 and 2400 px wide (WebP)
- `_headers` — tells search engines not to index the site (remove it, and the robots meta tag in index.html, to go public)

No build step: Cloudflare deploys automatically on every push to `main`.
