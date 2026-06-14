---
name: add-marketing-page
description: Add a new public marketing page/route to the Kaynos site so it renders, prerenders, gets SEO, and lands in the sitemap. Use when adding a new page, route, or landing page under src/pages.
disable-model-invocation: true
---

# add-marketing-page

Adding a route touches three places that must agree, or the prerender/SEO build verification fails. Follow all steps.

```
- [ ] Page component in src/pages/ (or src/sections/ for home blocks)
- [ ] <Route> added in src/App.jsx
- [ ] Entry added to scripts/publicRoutes.mjs publicRoutes[]
- [ ] <Seo title path description /> rendered in the page
- [ ] npm run build passes (prerender + SEO verification)
```

## Steps

1. **Component** — create `src/pages/<Name>.jsx`. Reuse layout components (`Navbar`, `Footer`, `CtaButton`, `LegalLayout` for policy pages).
2. **SEO** — render `<Seo title="…" path="/your-path" description="…" />` (`src/components/Seo.jsx`). Title ≤ 60 chars, description ≤ 160. Don't hand-write `<Helmet>` meta. `path` must equal the route path.
3. **Route** — add `<Route path="/your-path" element={<YourPage />} />` to `src/App.jsx`.
4. **Canonical route list** — add `{ path: "/your-path", priority: "0.x", changefreq: "monthly" }` to `publicRoutes[]` in `scripts/publicRoutes.mjs`. Add `e2eHeading: /your h1/i` if it has a nav smoke test. This list drives the sitemap and prerender artifacts — skipping it means the page won't prerender and the build's SEO verification fails.
5. **Verify** — `npm run build` (runs prerender + `verify-prerender-seo.mjs` + sitemap generation). Then a real browser/Playwright check for layout, not just build success.

## Notes

- Copy/data belongs in `src/config/` (`business.js`, `pricing.js`, `urls.js`) and `src/data/` — don't hardcode prices/URLs in components.
- Cross-site links (to `kaynos` app or `kaynos-docs`) go through `src/config/urls.js`.
