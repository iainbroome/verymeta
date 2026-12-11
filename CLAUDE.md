# Very Meta website

Single-page static site for Very Meta, Iain Broome's freelance content design studio. Plain HTML and CSS, no build step. Hosted on GitHub Pages from `main`, so **every push to `main` goes live** at https://verymeta.com within about a minute.

## Files
- `index.html` – the whole page
- `css/style.css` – all styles. When you change it, bump the `?v=` date on its link in `index.html` so browsers fetch the new version
- `assets/images/` – logo, photos, icons, divider SVG
- `fonts/` – self-hosted Atkinson Hyperlegible Next (variable woff2, SIL OFL)
- `CNAME` – custom domain for GitHub Pages. Don't delete or rename it.

## Working on it
- `git pull` before starting: changes are also pushed from elsewhere.
- Preview with `python3 -m http.server 8000` and open http://localhost:8000. Opening `index.html` directly (file://) hides the squiggle dividers, because they are CSS masks.
- Show Iain the change and get his OK before pushing, since a push is a live release.

## House rules
- **Colour:** brand colour is `#4f47da` (`--brand` / `--brand-text` in `style.css`). Use it for links, accents, dividers and coloured boxes. Don't introduce other accent colours without asking.
- **Dark mode:** every colour comes from the CSS variables at the top of `style.css`, with dark values under `[data-theme="dark"]` and the `prefers-color-scheme` block (keep the two in sync). The toggle sets `data-theme` and saves it in localStorage. Check new colours pass AA in both modes; dark links use `#a9a4ff`.
- **Font:** Atkinson Hyperlegible Next, self-hosted from `fonts/`. Never link Google Fonts or any other font CDN.
- **Accessibility:** must meet WCAG 2.2 AA. Text contrast at least 4.5:1, a sensible heading order (one hidden H1, then H2 sections), descriptive alt text and link names. Run axe-core at desktop and 375px widths after changes and fix anything it flags.
- **Sizing:** everything is in `rem` and scales off the root font size: 16pt above 1680px, 19px from 737–1680px, 12pt (16px) on phones. Keep new sizes in `rem`.
- **Layout:** content is a left-aligned column (`.column`, max 40rem) with a fluid left indent. Grey and coloured boxes and the squiggle dividers stay inside the column.
- **Copy:** UK English, curly apostrophes and quotes (’ “ ”), en dashes for ranges (2017–2026). Plain, clear language.
- **Third parties:** the only external script is the Ghost signup embed for plainenglish.club in the newsletter box. Don't add analytics, trackers or other embeds without asking.
- **Footer year:** a small script sets the current year automatically, so don't hard-code a new one.
