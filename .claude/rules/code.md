---
paths:
  - "app/**"
  - "components/**"
  - "utils/**"
  - "*.js"
  - "*.mjs"
  - "package.json"
  - ".github/workflows/**"
---

# Code rules

- `output: 'export'`: nothing that needs a server (API routes, server actions,
  middleware, runtime revalidation). Dynamic routes need `generateStaticParams`.
- Content comes from `data/*.json`; don't hardcode it in components.
- Images are plain `<img>` (the optimizer is off for static export).
- `NEXT_PUBLIC_BASE_PATH` is not applied to those `<img>` paths, so a
  project-page (sub-path) deploy would break them. The live site uses no base path.
- Tailwind 4 is configured in `app/globals.css`; there is no
  `tailwind.config`. Dark mode is the `.dark` class on `<html>`, so give new
  UI `dark:` variants.
- The pre-paint theme script in `app/layout.tsx` and
  `components/ThemeToggle.tsx` share the `localStorage` key `theme` and its
  defaults. Change them together.
- A new page section or content type needs wiring in `app/page.tsx`,
  `NAV_ITEMS` in `components/layout/Navbar.tsx` and `utils/searchIndex.ts`. A
  new route also goes in `public/sitemap.xml`.
- `react-hooks/set-state-in-effect` is off on purpose (reason in
  `eslint.config.mjs`).
- Keep the `overrides.next.postcss` pin in `package.json`: it clears Dependabot
  alerts for the `postcss` nested in Next.
