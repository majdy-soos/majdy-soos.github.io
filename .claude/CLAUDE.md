# majdy-soos.github.io: rules for any agent working on this repo

Portfolio of Majdy Al-Sous, a DFM design engineer: sheet metal, weldments, machine design, CFD and FEA.
It is also the site of his freelance practice, **Fully Defined** (FD monogram in `images/brand/`).
The site is served by GitHub Pages straight from `main`, so anything merged into `main` goes live within a minute.

## How to work
- **Never push to `main`.** Work on a branch (`plate/ms-0xx-short-name` or `audit/YYYY-MM`) and open a pull request. Majdy reviews and merges.
- Keep pull requests small: one plate, or one group of related fixes. In the PR description, list what changed and anything Majdy must check by eye.
- Never delete or rename existing assets. Every path under `images/`, `videos/`, `files/` and `docs/` is linked from LinkedIn, CVs and emails.
- Never touch an existing plate's content unless the task is about that plate.
- Write months as numbers (11/2026), never as month names.
- Before opening a PR, check the page at desktop width and at phone width (375 px) in a browser.

## Structure
- `index.html` is the whole site: inline CSS, inline JS, no build step and no framework. Keep it that way.
- Plates are entries in `const PROJECTS = [ ... ]`. Order = plate number, so append new plates at the end.
  Roman numerals come from `ROMAN[i]` automatically. `ROMAN` currently stops at XXX, so extend it before plate XXXI.
- Plate fields: `id` (`ms-0xx`), `org` (tayyem | steelx | artmedia | freelance | research), `cat` (space-separated: cfd fea fab mech),
  `tag`, `brief`, `title`, `summary`, `metric`, `v` (cache-bust: bump it when a plate's images are replaced), `meta{Role, Client, Employer, Material, Tools, Year}`,
  `overview`, `approach`, `results[]` (`<b>` for the key figure), `videos[]` `{file, poster, portrait?, caption}`, `docs[]` `{label, file}`,
  `groups[]` `{t, reg, count, spec?, imgs[{f, c, hl?, p?}]}`. `hl` = highlight image, `p` = portrait image.
- Asset naming: `images/ms-0xx-cover.jpg`, `images/ms-0xx-<f>.jpg` (the `f` key from groups), `videos/ms-0xx-v1.mp4`, `images/ms-0xx-v1-poster.jpg`, `files/ms-0xx-<name>.pdf`.
- A new org or discipline also needs its filter button (`data-o` / `data-f`) in the hero.
- Update the plate count wording ("Twenty-one plates…") in `<meta name="description">` and `og:description` when plates are added.

## Design language: keep it, don't reinvent it
- Dark navy base, brass/gold as the main accent, red as a second accent. Glass cards, transparency, rounded (filleted) corners, never sharp ones.
- Home: flow-field canvas background, a full-viewport 3D **drum** of plates (cover image plus a short title). Discipline and organisation filters. A compact badge row in the hero.
- A plate enlarges, and is clickable, the moment the cursor is on it. The entrance and exit transitions mirror each other (the plate zooms in from the drum and back out to it).
- Project view (desktop, wider than 760 px): a one-screen **bento** with no page scrolling. On the left are the title tile and the cover tile. On the right is one tile per sheet (group), plus tiles for Motion (videos), Drawings & reports (docs) and Engineering notes, packed by `bxPack()`. Clicking a tile grows it into a panel over the grid, and closing shrinks it back to the same tile. The drum zooms into the cover tile and back out. Phones keep the stacked project view.
- Phone: nothing wider than the screen. A sideways swipe spins the drum, and the centre plate is the enlarged one. Keep the separate phone layout coherent.
- Badges must render sharp (no upscaled raster).
- Never show an empty or placeholder box (a bare number, a blank tile). Every tile shows real content: an image, a document preview or text.
- Every PDF in `docs/` or `files/` has a first-page preview at `images/docthumbs/<pdf-name>.jpg`, rendered with `pdftoppm -f 1 -l 1 -scale-to 1200 -jpeg`. Make one for each new PDF.
- Images in tiles always show in full (fit, over a blurred copy). Never crop them to fill a box.
- Tone of the text: engineering and factual. Numbers, materials, thicknesses, processes. No marketing fluff.

## Media rules
- **Cover image:** pick the image that best attracts attention, and explain the choice in the PR. Crop only to remove junk (desktop, UI, clutter), never to force an aspect ratio, and say in the PR what was cropped.
- Every image and video carries the watermark. It stays small and transparent and must not spoil the project.
- Videos start on the content: trim away recording software and desktop. Make a poster frame for every video.
- Compress: JPG at about 80–85% quality and at most 2400 px on the long side. MP4 in H.264, web-optimised (`-movflags +faststart`). No single file over about 15 MB.
- A new plate's PR carries only that plate's assets plus `index.html`. Never re-commit earlier plates' files.

## Content facts
- Contact: majdy32047@gmail.com · +962 79 901 1646 · linkedin.com/in/majdy-soos
- Organisations: TAYYEM Engineering Industries (current), SteelX Jordan, Art Media Group, freelance, research. List no other employers.
