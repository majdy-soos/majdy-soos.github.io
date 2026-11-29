---
name: site-audit
description: Periodic health check and improvement pass on the portfolio site — broken links, heavy assets, phone layout, SEO/metadata, accessibility, stale content — delivered as one pull request. Use for scheduled monthly runs or when Majdy asks to "improve the site".
---

# Site audit

Read `.claude/CLAUDE.md` first. Work on the branch `audit/YYYY-MM`.

## Check
1. **Links and assets:** every path referenced in `index.html` (covers, `imgf` images, videos, posters, `docs`, the files in `DOCS`) exists in the repo. Every external link returns a working page.
2. **Weight:** flag any image over about 1 MB or 2400 px, and any video over about 15 MB or missing `faststart`. Recompress where it can be done without visible loss.
3. **Phone (375 px) and tablet (768 px):** no horizontal overflow, the drum swipes, the centre plate is enlarged, the project view is readable.
4. **Desktop:** the hover-to-enlarge works, the transitions mirror each other, the drawing roll turns with the wheel, the cover doesn't fill half the screen, the badges are sharp.
5. **Console:** no errors on load or when opening any plate.
6. **Metadata:** the plate count in the description and OG tags matches `PROJECTS.length`, the JSON-LD is valid, the OG image exists, and every image has alt text.
7. **Content:** typos, inconsistent units (mm, Ø), captions that don't match their images, and plates missing `meta` fields.

## Deliver
- Fix the safe items directly: broken paths, metadata, compression, alt text, typos.
- Design changes (layout, effects, new sections) go in the PR body as **proposals only**. Don't implement them unless Majdy asked for them.
- Open one PR titled `Site audit MM/YYYY`, with a short checklist of what was found, what was fixed, and what is proposed.
- If nothing needs fixing, don't open a PR. Report "no issues found" instead.
