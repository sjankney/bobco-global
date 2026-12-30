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
- `SHEET_URL`: the web app URL for the league tracker sheet. It saves testimonials for approval, returns the approved ones, and returns the race winners and final standings for the League page (`?view=league`). While it is empty, a new testimonial shows only to the visitor who wrote it, until they leave the page.
- `FILED` and `FILED_ON`: the race winners and final standings built into the page. The League page shows these until the live copy arrives, or if the sheet can't be reached.

## League page

Every table on the League page is worked out in the browser from two lists: race winners and final standings. A new race in the sheet reaches the site within a few minutes, with no commit needed. The current season reads "In progress" and ranks owners by race wins until the sheet has a champion for it.
