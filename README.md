# Quarkyard

Free interactive science simulations at https://quarkyard.com (split out of ipassedmath.com).

## Stack
- Plain HTML, no framework, no build step. Each simulator is one self-contained `index.html`.
- Hosted on Cloudflare Pages, auto-deploys on push to `main`. Build command: none. Output directory: `/` (repo root).

## Layout
- `index.html` — the hub page (was `ipassedmath.com/simulators/`); thumbnails in `thumbs/`
- `<name>-simulator/index.html` (+ `index-es.html` for Spanish where available)
- `ice-vs-cold-water/`
- `_redirects` — old `/simulators/` and lesson-numbered URLs
- `_headers` — marks the `quarkyard.pages.dev` copy noindex
- `sitemap.xml`, `robots.txt` — for search engines

## SEO notes
- Every page has `<link rel="canonical">` pointing at its clean URL on `https://quarkyard.com` (no `www`, no `.html`; Cloudflare Pages redirects `/x/index.html` to `/x/` and `/x/index-es.html` to `/x/index-es`). Spanish pages also carry `hreflang` links to their English twin.
- New page: add the canonical tag (copy from a sibling page) and a line in `sitemap.xml`.

## Local preview
`python3 -m http.server 8080` from the repo root, then open http://localhost:8080
