# BobCo Global

A deadpan parody corporate website. It is a static site with no build step.

- `index.html` is the whole site: pages, styles and scripts. Pages are hash routes such as `#league` and `#products`.
- The `.png` and `.jpg` files are the logos and photos it uses.

## Preview

Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

## Hosting on Cloudflare Workers

`wrangler.jsonc` tells Cloudflare to serve this folder as a static site. Leave the build command blank and use `npx wrangler deploy` as the deploy command.

`.assetsignore` lists the files that stay off the site. This repository is public, so don't commit private files.

## Settings in `index.html`

- `EMBED`: `true` plays the YouTube videos on the page. `false` shows links instead.
- `SHEET_URL`: the web app URL that saves testimonials for approval and returns the approved ones. While it is empty, a new testimonial shows only to the visitor who wrote it, until they leave the page.
