# MUMTD STUDIO — GitHub Pages Mirror

Static mirror of the published website [mumtdstudio.com](https://mumtdstudio.com), maintained in this repository so the site can be previewed, backed up and versioned on GitHub.

## What this repository contains

- `index.html` — home page (English)
- `work/`, `capabilities/`, `about/`, `contact/` — English inner pages
- `ar/` — Arabic pages, including `ar/work`, `ar/capabilities`, `ar/about`, `ar/contact`
- `food-menu-photography-taif/` and `ar/food-menu-photography-taif/` — case-study pages
- `assets/` — images, videos, fonts and the compiled CSS/JS bundles
- `404.html` — fallback page for unknown routes
- `.nojekyll` — disables Jekyll processing on GitHub Pages

## Canonical site and indexing

The canonical website is **https://mumtdstudio.com**, hosted on Manus. This mirror is intentionally excluded from search engines:

- every page includes `<meta name="robots" content="noindex, follow">`
- `robots.txt` disallows all crawlers
- every page keeps `rel="canonical"` pointing to the production domain

That way the GitHub copy never competes with the real site in search results.

## Updating the mirror

The mirror is a snapshot of the published build. To refresh it after the Manus project changes, re-download the routes and the `assets/` directory from the production site, then commit the result. Editing these files directly is possible for quick fixes but is not the recommended long-term workflow; the editable source lives in the Manus project.

## Connecting the editable source

The Manus website project can be connected to GitHub from its page in Manus (GitHub connection), which transfers the full source code and commit history to a private repository. This mirror can then be retired or kept as a preview.
