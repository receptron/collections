---
name: watchlist
description: A personal movie and TV-show watchlist. Use whenever the user asks
  to add, list, update, or remove a film / drama / anime ("add this movie",
  "I watched that show", "put it on my watchlist", "write up what I thought of
  this film", "stuff I want to watch on Netflix"). Records live at
  `data/watchlist/items/<id>.json`; the user views them at
  `/collections/watchlist`, rendered from `schema.json` by the host. All record
  I/O via the `manageCollection` tool (`getItems` / `putItems`).
---

# Movies & TV (schema-driven collection)

## Record shape
- `id` — kebab-case slug, primary key (the filename, no extension)
- `title` — string, required
- `image` — repo-relative path to a poster or thumbnail already downloaded
  under `data/watchlist/images/` (e.g. `data/watchlist/images/queens-gambit.jpg`).
  Never a remote URL. Shown as an `<img>` in the detail view only, not in the
  list table
- `type` — enum: `"Movie"` / `"TV Drama"` / `"Anime"` / `"Documentary"` / `"Other"`
- `mainActor` — string (lead actor; comma-separate several, as in "A, B")
- `genre` — string (e.g. "Sci-Fi", "Comedy", "Thriller", "Romance")
- `platform` — string (e.g. "Netflix", "Amazon Prime", "Disney+", "Apple TV+", "Hulu", "Theater")
- `synopsis` — multi-line text (keep it light on spoilers)
- `watched` — boolean; `true` once seen
- `rating` — `"★"` through `"★★★★★"` (enum, stored as the string). The UI shows
  it only when `watched: true`
- `impression` — markdown (review / reaction). The UI shows it only when
  `watched: true`

## What to do

**Add** — derive a kebab-case `id` from the title (e.g. `oppenheimer`,
`shogun-2024`). For a non-English title, romanize it or use the English release
title if there is one (`shin-godzilla`, `silent-tokyo`). Call `getItems` with
`fields: ["id"]` to check the ids already in use, and add a suffix such as `-2`
on a collision. Write the record with `manageCollection`'s `putItems` — the
server validates required / enum / primaryKey and returns `{ written, rejected }`;
read `problem` on anything rejected, fix it, and resend. For something not yet
watched, omit `watched`, `rating` and `impression` entirely.

**After writing the record, always go on to fetch the poster automatically** —
do not ask first. The procedure is under "Fetch poster image" below. Once you
have it, append `{ id, image }` with `putItems` in `mode: "merge"`.

**Fetch poster image** — save to `data/watchlist/images/<id>.<ext>` (filename
matching the record `id`, extension matching the actual format: `.jpg` / `.png`).
Put that repo-relative path in the `image` field. Try these two sources in
order:

1. **Wikipedia REST API** — `curl -s "https://en.wikipedia.org/api/rest_v1/page/summary/<article>"`
   (also try `ja.wikipedia.org` for Japanese works). Download `originalimage.source`
   from the JSON, or `thumbnail.source` if that is absent. URL-encode the article
   name, using the English or official title.
2. **A TMDB / TheTVDB poster URL** — if Wikipedia has no article, or its image
   is not a poster, search for `<title> poster site:themoviedb.org` and the like,
   then curl the direct `image.tmdb.org` link (`/t/p/w500/...`).

After downloading, confirm the file really is an image (with `file` or similar)
to catch HTML error pages, and move to the next source if it is broken. If
neither source works, leave `image` empty and say so — there is no third
fallback. Do not generate a poster: image generation lives in the `media` tool
group, and this project registers only `render` and `data`.

**List** — fetch with `getItems` (pass `ids` / `fields` to keep results small);
don't recite every record in chat. Point the user at `/collections/watchlist`
for the full table. If asked for a subset, as in "what do I still want to
watch?", read with `getItems` and return just the ones with `watched: false`
(or unset) as a bulleted list.

**Update / mark watched / rate** — `putItems` with `mode: "merge"` and a partial
row `{ id, <changed fields> }` (the default upsert replaces the whole record).
When told something has been watched, set `watched: true`, then write `rating`
(`"★"` through `"★★★★★"`) and `impression`. An impression may be several
markdown paragraphs. Do not embellish the user's own words.

**Delete** — `deleteItems` with the record `ids`. Then delete the poster at
`data/watchlist/images/<id>.<ext>` yourself: `deleteItems` removes the record,
not the image the record referenced, and the directory otherwise fills up with
orphans no record points at.
