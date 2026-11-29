---
name: add-plate
description: Add a newly finished project to the portfolio as the next plate (ms-0xx), from images, videos, PDFs and a description Majdy provides. Use when he says "add this project", "new plate", or "put this on the portfolio".
---

# Add a plate

Read `.claude/CLAUDE.md` first. Its rules override anything here.

## 1. Gather the material
You need from Majdy:
- the files: images, videos, drawings and reports as PDF
- a few lines on the project: client, employer/org, what was designed, materials and thicknesses, tools, year, and key numbers

If something essential is missing (the org, or what the project actually is), ask once. Otherwise make reasonable choices and list them in the PR.

## 2. Pick the next number
The next number is the highest `id` in `PROJECTS` plus 1. `ms-028` (the CPU heat sink study) is reserved: it was delivered but isn't live yet, so never reuse that number. Create the branch `plate/ms-0xx-<short-name>`.

## 3. Prepare the media
1. Look at every image. Pick the cover and write down why. Group the rest into 2–5 sheets, for example Design Intent / Renders, Drawings, Simulation, Production / Shop floor, Installed.
2. Crop only to remove junk, and note each crop for the PR.
3. Check that every file carries the watermark, small and transparent. If one is missing, add it in the same style as the existing plates.
4. Videos: trim to the content, encode as H.264 with `-preset veryfast -crf 23 -movflags +faststart`, and extract a poster frame.
5. Name the files per `.claude/CLAUDE.md` and compress them.
6. For each PDF, render its first-page preview to `images/docthumbs/<pdf-name>.jpg`.

## 4. Write the plate
Append one object to the end of `PROJECTS`, following ms-030 and ms-031 as the reference for length and tone:
- `brief`: one line. `summary`: 2–3 sentences. `metric`: 3–4 key figures separated by ` · `.
- `overview`: the problem. `approach`: how it was solved (the DFM decisions, the materials, the process). `results`: 4–6 bullets, with the key number in `<b>`.
- One caption per image, describing what is actually in the picture.
- Set the `org` and `cat` filters correctly. If the org or discipline is new, add its filter button.
- Update the plate count in the meta description and `og:description`. If `ROMAN` is too short, extend it.

## 5. Check
- Open the site and the new plate at desktop width and at 375 px. Check that the cover and title show on the drum, the drawing roll turns, the videos play, the PDFs open, and nothing overflows on the phone layout.
- The console must be free of errors.

## 6. Pull request
Title: `Plate <ROMAN> / ms-0xx — <title>`. In the body, give the cover choice and why, the crops made, the assumptions made, and what Majdy should look at. Never merge it yourself.
