# zszanto.github.io

Zoltán Szántó's academic personal site. Next.js 16 (App Router) + React 19 +
TypeScript + Tailwind 4, exported as a fully static site: no server, no
database, no API keys. `README.md` is the human overview; `utils/data.ts` is
the content schema documentation.

## Run

```bash
./run.sh                  # dev server via docker compose, http://localhost:20020
DEV_PORT=4000 ./run.sh    # other port
```

- Node is not needed on the host. Config lives in `docker-compose.yml`.
- After changing dependencies: `docker compose down -v`, then `./run.sh`
  (`dev_node_modules` is filled from the image only once).
- `container_name` is fixed, so only one checkout can run it at a time. In a
  second worktree, use Node 22 on the host instead:
  `npm ci && npm run build && python3 -m http.server -d out 20021`.

## Check

- `npm run build` is the gate: it type-checks and exports to `out/`. CI runs
  nothing else, and there is no test suite.
- `npm run lint` currently crashes on startup (`typescript-eslint` does not
  support the installed TypeScript 7). Don't read that as a finding in your
  change.

## Deploy

Every push to `master` goes live: `.github/workflows/deploy.yml` runs
`npm ci` and `npm run build`, then publishes `out/` to GitHub Pages at
https://zszanto.github.io. There is no staging, so a merge is a release.

## Where things are

- `data/*.json`: all content. Updating the site usually means editing only these.
- `app/`: routes `/`, `/road`, `/teaching`, `/teaching/[slug]`.
- `components/`: page sections and UI; `components/layout/` is nav and footer.
- `utils/`: `data.ts` (content types), `searchIndex.ts` (client-side search), `site.ts` (site URL).
- `public/`: served as is (`images/`, hand-maintained `sitemap.xml`).
- `.claude/rules/`: `content.md` (data, images), `code.md` (app, components, build).

## Hard rules

- The repo and the site are public. Anything committed, photos and their
  metadata included, is published.
- Leave the `old-hugo-academic` branch and tag alone: they preserve the
  previous site.
