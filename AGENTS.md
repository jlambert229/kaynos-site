# AGENTS.md — Kaynos Site

Marketing site for Kaynos (React 19 + Vite, prerendered to static HTML). Source in `src/`, build/verify scripts in `scripts/`. Detailed conventions live in `.cursor/rules/` (auto-loaded) and `CLAUDE.md`.

## Commands

| Task | Command |
| --- | --- |
| Dev | `npm run dev` |
| Build | `npm run build` (`scripts/build.mjs` + long `postbuild` SEO/CSP/header verify chain) |
| Unit tests | `npm test` (Vitest) |
| E2E | `npm run test:e2e` (variants: `:chromium`, `:firefox`, `:webkit`, `:ios`, `:mobile`) |
| Lint | `npm run lint` (ESLint) |
| Verify deployed headers | `npm run verify:remote-headers` |

## Working here

- **Adding a page?** Use the `add-marketing-page` skill — route must be added to both `src/App.jsx` and `scripts/publicRoutes.mjs`, with `<Seo>` rendered, or the build's prerender/SEO verification fails.
- **Header/CSP/redirect changes** only prove correct on a real Netlify deploy — verify on the deploy preview before merging (see the `deploy-headers` rule).
- **Build economy:** each PR = 2 Netlify builds against a monthly quota. Bundle related fixes into one PR.
- Default branch is `main`. No secrets in the repo (Figma/API tokens → local env or CI).
