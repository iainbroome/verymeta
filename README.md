# Very Meta – static site

Plain HTML/CSS rebuild of the Carrd site at https://verymeta.com/ (December 2026).

- `index.html` – the whole page
- `css/style.css` – all styles (values measured from the Carrd site, one 736px breakpoint)
- `assets/images/` – wavy divider and bullet SVGs (extracted from Carrd's CSS) plus photos/logo

## Third-party bits
- Newsletter sign-up uses Ghost's embeddable signup form (script from cdn.jsdelivr.net, posting to plainenglish.club). Works on any static host, no change needed.
- Font: Atkinson Hyperlegible Next, self-hosted in `fonts/` (SIL Open Font License, see `fonts/OFL.txt`). No requests go to Google.
- No analytics or other embeds are loaded.

## Hosting
Hosted on GitHub Pages from the `main` branch. `CNAME` sets the custom domain (verymeta.com); `.nojekyll` serves files as-is.
