# Art Gallery 3D — monthly art feed

This repository is the **content feed** for the Android app *Art Gallery 3D* (`com.artgallery3d.app`, v1.4+).
The app reads `feed.json` from here about once a week (and when you tap **Check for new art** in Art settings),
downloads any new artworks it doesn't have yet, checks each file's SHA-256, and adds them to the gallery,
carousel, filters, favorites, Art credits and "Set as wallpaper" — no app update needed.

App reads: `https://raw.githubusercontent.com/Sirmantune/art-gallery-feed/main/feed.json`
Images are loaded relative to: `https://raw.githubusercontent.com/Sirmantune/art-gallery-feed/main/`

## Adding this month's art (checklist)
1. Pick works that are **CC0, public domain, CC BY or CC BY-SA only** (verify on the source page, e.g. the
   Wikimedia Commons file page). No NC / ND licences, no "all rights reserved", no AI-scraped look-alikes.
2. Convert to WebP (long side ≤ 2880 px, short side ≥ 1440 px ideally, quality ~85) and put it in
   `images/YYYY-MM/<slug>.webp`.
3. Get the SHA-256: `sha256sum images/2026-12/<slug>.webp` (lowercase hex) and the pixel width/height.
4. Add an entry to `works` in `feed.json` (see the schema below / `FEED_SCHEMA.md` in the app project),
   set `addedMonth` to the month (e.g. `2026-12`) and bump `updated`.
5. Validate the JSON (e.g. `python3 -m json.tool feed.json`) **before** pushing. A broken file is ignored by
   the app (people keep what they have), but nobody gets new art until it's fixed.
6. Commit and push to `main`. Phones pick it up within about a week, or right away via **Check for new art**.

Works with the newest `addedMonth` get a **New this month** badge in the app.

## Removing a work
- Just deleting an entry from `works` does **not** remove it from phones — people keep art they already have.
- For a licence problem or takedown, keep the entry and add `"withdrawn": true`. Phones then delete the file
  and the entry on their next check. You can delete the image file from `images/` at the same time.
- Never reuse an `id` for a different artwork.

## Entry format
```json
{
  "id": "2026-12-01",
  "title": "Title of the work",
  "artist": "Artist name",
  "country": "Country",
  "year": "2021",
  "style": "Digital",
  "mood": "Dreamy",
  "description": "One or two sentences about what you see.",
  "image": "images/2026-12/artist_title.webp",
  "width": 2000,
  "height": 2800,
  "sha256": "64 lowercase hex characters",
  "license": "CC BY 4.0",
  "licenseUrl": "https://creativecommons.org/licenses/by/4.0/",
  "sourceUrl": "https://commons.wikimedia.org/wiki/File:...",
  "attribution": "Artist, Title (2021). CC BY 4.0, via Wikimedia Commons.",
  "identityNote": "Optional: only when a reputable source states it",
  "identitySourceUrl": "https://... (required if identityNote is set)",
  "contentNote": "Optional: e.g. mild fantasy violence",
  "addedMonth": "2026-12"
}
```
`style` and `mood` may also be arrays of strings (e.g. `["Digital","Fantasy"]`).

See `LICENSES.md` for the licence rules.
