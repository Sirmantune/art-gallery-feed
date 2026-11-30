# Art Gallery 3D — monthly art feed schema (schemaVersion 1)

App version: 1.4 (versionCode 5) and later.
Feed file: `https://raw.githubusercontent.com/Sirmantune/art-gallery-feed/main/feed.json`
Image base: `https://raw.githubusercontent.com/Sirmantune/art-gallery-feed/main/` (each `image` is relative to it)
The base URL is one constant in the app: `BuildConfig.ART_FEED_BASE_URL` (app/build.gradle.kts).

## Document
```json
{
  "schemaVersion": 1,
  "updated": "YYYY-MM-DD",
  "works": [ { ...work... } ]
}
```
| Field | Type | Required | Notes |
|---|---|---|---|
| `schemaVersion` | int | yes | Must be `1`. Any other value → the app ignores the whole feed (keeps current art). |
| `updated` | string | no | Date of the last edit, shown nowhere critical. |
| `works` | array | yes | May be empty. |

## Work
| Field | Type | Required | Rules |
|---|---|---|---|
| `id` | string | yes | Unique and **never reused**, e.g. `2026-12-01`. |
| `title` | string | yes | |
| `artist` | string | yes | |
| `country` | string | no | |
| `year` | string/number | no | |
| `style` | string or string[] | no | `"Digital"`, `"Digital, Fantasy"` or `["Digital","Fantasy"]`. Used as filter chips (existing chips: Digital, Fantasy, Sci-Fi, Space Art, 3D Render, Anime, Street Art, Photography, Surreal, Abstract, Pride; new values get their own chip). |
| `mood` | string or string[] | no | Existing: Calm, Joyful, Dreamy, Bold, Dark, Melancholy. |
| `description` | string | no | 1–2 sentences. |
| `image` | string | yes | Relative path, only `A-Z a-z 0-9 . _ / -`, no `..`, e.g. `images/2026-12/artist_title.webp`. WebP recommended, ≤ 40 MB (aim for 1–3 MB). |
| `width`, `height` | int | recommended | Pixel size of the image. |
| `sha256` | string | yes | 64 lowercase hex chars of the image file. A mismatch → the file is discarded and retried next check. |
| `license` | string | yes | Only `CC0`, `Public domain`/`PD`/`Public Domain Mark`, `CC BY x.y`, `CC BY-SA x.y`. NC/ND/other → entry skipped. |
| `licenseUrl` | string | yes | Licence deed URL. |
| `sourceUrl` | string | yes | Where the licence was verified (e.g. Commons file page). |
| `attribution` | string | yes | Credit line shown in the detail card and Art credits. |
| `identityNote` | string | no | Only when a reputable source states it; requires `identitySourceUrl`. |
| `identitySourceUrl` | string | with identityNote | |
| `contentNote` | string | no | Shown in the detail card as "Note". |
| `addedMonth` | string | yes | `YYYY-MM`. Works with the newest `addedMonth` get the **NEW** badge and the "New this month" filter. |
| `withdrawn` | bool | no | `true` = licence takedown: phones delete the file and entry. Only `id` is needed then. |

Invalid entries are skipped individually (the rest still installs). Malformed JSON, HTTP errors (404 etc.) or no
network leave the user's art untouched.

## App behaviour
- **When:** WorkManager periodic job every 7 days (flex 1 day), network connected + battery not low; plus
  **Art settings → Check for new art**.
- **Download:** only works not stored yet; SHA-256 verified; saved in app-private `files/feed_art/`; recorded in
  Room table `feed_works` (database v3).
- **Removed from feed:** stays on the device. **`withdrawn: true`:** deleted from the device.
- **User removes a work** (detail card → Remove from device, or Art settings → Remove): file deleted, entry kept as
  hidden so it isn't downloaded again; "Get them back" in Art settings re-enables them.
- Feed works behave like bundled works: carousel, grid, filters, favorites (painting ids 1,000,000+), Art credits,
  Set as wallpaper, share, widget.
- **Privacy:** plain HTTPS GETs to raw.githubusercontent.com; no account, cookies, identifiers or user data sent.

## Example
See `sample-feed.json` next to this file (one example entry; its hash is illustrative).
