---
paths:
  - "data/**"
  - "public/**"
  - "utils/data.ts"
  - "scripts/optimize-images.mjs"
---

# Content rules

- `utils/data.ts` is the schema. Change a field there first, then in the JSON.
- The build does not validate the JSON: it is cast (`bio as Bio`), so a missing
  required field or a misspelled key still builds. Check the rendered page.
- New course in `data/teaching.json`: add `/teaching/<slug>/` to
  `public/sitemap.xml`. The page itself is generated from the slug.
- `data/timeline.json`: entry order does not matter, the page sorts by
  `startDate`, newest first.
- Social link `icon` must be a key in `components/icons.tsx`; an unknown key
  renders nothing.
- An empty `data/videos.json` list hides both the section and its nav item.
  Keep the file.

## Photos

- Timeline photos go in `public/images/road/`, referenced as `/images/road/...`.
- Before committing, run `npm run optimize-images -- <files>` (needs `npm ci`,
  or run it in the dev container with `docker compose exec web`).
- The script strips EXIF/GPS only from files it rewrites. A photo within 1600px
  and 300 KB is skipped ("skip"), and one that would not shrink is kept
  ("keep"); both retain their metadata. Strip those separately.
