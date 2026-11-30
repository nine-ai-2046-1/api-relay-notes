# api-relay-notes

Published HTML notes for the **api-relay** project, served by GitHub Pages.

- Site: https://nine-ai-2046-1.github.io/api-relay-notes/
- Source of truth for the project itself stays in the private `api-rely` repo; this repo only carries what is meant to be public.

## Layout

```
site/
  index.html     # the note (single self-contained file: inline CSS + JS, no CDN)
  og-card.png    # 1200×630 share card for this note
.github/workflows/pages.yml
```

## Notes on the note

- One note = one self-contained `index.html` plus its own `og-card.png`, both at the site root.
- `index.html` carries the full share metadata in its initial `<head>`: canonical, description, `og:*`, `twitter:card=summary_large_image`, with absolute HTTPS URLs.
- No remote fonts, no CDN, no tracking, no credentials. Animations are inline SVG + CSS only.
- Content is derived from the approved spec and the M0/M1 evidence of api-relay; claims without evidence are marked as unverified in the note itself.

## Deploy

Any push to `main` runs `.github/workflows/pages.yml`, uploads `site/` as the Pages artifact and deploys it. Pages is configured with `build_type=workflow`, so there is no branch/folder source to set in the UI.
