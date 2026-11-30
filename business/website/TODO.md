# Website — Go-Live TODO

**Live:** https://delightful-beach-0f15e0200.5.azurestaticapps.net/
**Status (21 Nov 2026):** deployed via GitHub Actions → Azure Static Web Apps (Free). Contact form
writes to Table Storage (working). Single source of truth for values is `site.config.json`; `build.mjs`
stamps it into `dist/` at deploy.

## Done

- [x] Single-source config (`brand`, `domain`, `email`, `phone`, `address`) + `build.mjs`
- [x] SWA workflow: stamp → deploy `dist/` + `api/`
- [x] Live site; contact form → Table Storage confirmed
- [x] Canonical / og:url / `robots.txt` / `sitemap.xml` use the live domain
- [x] Fixed canonical tag bug (`how-it-works.html`); pricing reconciled to €8,000 (Base tier)

## Fix later (priority order)

1. [ ] **Real contact email** — blocker for public marketing + legal pages. Placeholder
   `hello@veriflow.example` is non-routable. Set `email` in `site.config.json`.
2. [ ] **Copy accuracy** — replace "carbon taxes" → "carbon charges/cost" in `index.html`
   (title/og/hero) and `CBAMSample.html`; soften **"Methodology Reviewed by Independent
   Specialists"** (the review is planned, not done).
3. [ ] **Legal review** — `privacy.html` / `terms.html` are drafts; update controller + contact.
4. [ ] **Flip `noindex`** in `staticwebapp.config.json` + submit sitemap — only after 1–3.
5. [ ] **Soft-404** — unknown URLs currently return `200` + 404 page; tighten
   `staticwebapp.config.json` if SEO matters.
6. [ ] **Contact-form email notification** — currently Table Storage only, no email alert (risk of
   missed leads). Options: Azure Communication Services / Logic App.
7. [ ] **Custom domain** (optional) — attach in SWA, managed cert, update `domain` in config.
8. [ ] **Case study / proof** — add after the first pilot (needs consent).

## How to change values

Edit `business/website/site.config.json` → commit → push. The workflow rebuilds automatically.
Do **not** edit the placeholder literals in the HTML pages directly.
