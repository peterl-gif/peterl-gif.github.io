# Peter Leeb personal website

Live at https://peterleeb.com. This repo is the source for the site. GitHub requires the name `peterl-gif.github.io` for a user site, and anything on `main` is published automatically.

## Files

- `index.html`: the whole page (bio, career, advising, links)
- `stylesheet.css`: fonts, colors and layout
- `PeterLeeb.jpg`: profile photo
- `CNAME`: tells GitHub Pages to serve the site at peterleeb.com

## How it works

- Commit to `main` and the site redeploys in about a minute. There is no build step.
- The domain is registered at Squarespace. DNS points to GitHub: four A records on the root and a `www` CNAME to `peterl-gif.github.io`.
- Layout is adapted from Jon Barron's open template (https://github.com/jonbarron/jonbarron.github.io).

## Conventions

- One repo per website or company. Name each repo for what it is, for example `acme-llc-site`.
- Try big redesigns on a branch first and merge to `main` only when approved.
- Keep confidential job-search details off the public site.

## Build log

- 2026-12-29: Site built from the Jon Barron template, content migrated from the old Google Site, intro rewritten, custom domain peterleeb.com connected with HTTPS.
- 2026-12-30: Added "Talks and writing" section (one embedded Vimeo video, one linked thumbnail, one Substack essay). Stylesheet link now carries a ?v= number; bump it when CSS changes.
- 2026-12-30: Added "AI-Powered Sports (2024)" YouTube link to Talks and writing.
- 2026-12-30: Added TechRadar op-ed to Talks and writing; Governed Data headline now notes AWS and Lumen.
