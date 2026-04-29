# Checkpoints

Phased implementation plan for the portfolio site. Update statuses as work progresses.

**Status legend:** ☐ todo · ◐ in progress · ☑ done · ⊘ blocked / skipped

---

## Phase 0 — Planning & Docs

- [x] ☑ Capture design system from mocks → `designsystem.md`
- [x] ☑ Write agent conventions → `agents.md`
- [x] ☑ Phased checkpoint plan → `checkpoints.md` (this file)

## Phase 1 — Project Scaffold

- [x] ☑ Init `package.json` with Astro + Tailwind deps
- [x] ☑ Install dependencies (`npm install`)
- [x] ☑ `astro.config.mjs` with Tailwind integration
- [x] ☑ `tailwind.config.mjs` mirroring `designsystem.md` tokens
- [x] ☑ `tsconfig.json` (strict)
- [x] ☑ `src/styles/global.css` (Tailwind directives + base)
- [x] ☑ `.gitignore`
- [ ] ☐ `git init` + initial commit *(deferred — run when user wants)*
- [x] ☑ Verify build succeeds: `npm run build` (4 pages, 458ms)

## Phase 2 — Shared Shell

- [x] ☑ `BaseLayout.astro` — html shell, font links, meta, slot
- [x] ☑ `TopNav.astro` — fixed nav with active link prop
- [x] ☑ `Footer.astro` — three-column footer
- [x] ☑ Nav/footer wired into all four routes via layout

## Phase 3 — Page Stubs

Wire up routes with placeholder content using shared layout. Real content lands in Phase 4.

- [x] ☑ `src/pages/index.astro` (Home — `activeNav="home"`)
- [x] ☑ `src/pages/projects.astro`
- [x] ☑ `src/pages/resume.astro`
- [x] ☑ `src/pages/contact.astro`
- [x] ☑ All four routes generate static HTML (`dist/`)

## Phase 4 — Port Mocks to Pages

Convert each provided mock into the corresponding Astro page. Replace `data-alt` with real `alt`. Replace placeholder Google AIDA images with assets in `public/images/`.

- [x] ☑ Home — hero, IDE card, stats section ported from mock
- [x] ☑ Projects — bento grid (featured, icon, image, reversed-wide cards), CTA section
- [x] ☑ Resume — experience timeline, education cards, skill bars, infra chips, certs, philosophy callout
- [x] ☑ Contact — form (name/email/message), availability card, location card, GitHub/LinkedIn tiles, terminal quote. **Decide form backend** (Formspree / Firebase Functions / mailto).

## Phase 5 — Content & Assets

- [ ] ☐ Real project entries (titles, descriptions, links, screenshots)
- [ ] ☐ Real resume content (jobs, education, certs)
- [ ] ☐ Real bio/hero copy for Home
- [ ] ☐ Headshot / hero imagery
- [ ] ☐ Favicon (`/public/favicon.svg`)
- [ ] ☐ Open Graph image (`/public/og.png`, 1200×630)
- [ ] ☐ Replace all AIDA placeholder URLs

## Phase 6 — Polish

- [ ] ☐ SEO meta tags per page (title, description, og:*, twitter:*)
- [ ] ☐ `sitemap.xml` (via `@astrojs/sitemap`)
- [ ] ☐ `robots.txt`
- [ ] ☐ Focus-visible rings on interactive elements
- [ ] ☐ `prefers-reduced-motion` handling for `animate-pulse`
- [ ] ☐ Lighthouse pass: 95+ on Performance, Accessibility, Best Practices, SEO
- [ ] ☐ Mobile QA on real device
- [ ] ☐ Confirm WCAG AA contrast across all token pairs

## Phase 7 — Firebase Setup

- [x] ☑ `firebase.json` (hosting config, public dir, clean URLs, cache headers)
- [x] ☑ `.firebaserc` (project alias placeholder — replace `REPLACE_WITH_FIREBASE_PROJECT_ID`)
- [ ] ☐ `firebase login` (user action)
- [ ] ☐ Create Firebase project in console (user action)
- [ ] ☐ `firebase use --add <project-id>`
- [ ] ☐ Test deploy to default Firebase URL: `firebase deploy --only hosting`

## Phase 8 — Domain & Launch

- [ ] ☐ Add custom domain in Firebase Hosting console
- [ ] ☐ Add GoDaddy DNS records:
  - `A @ 151.101.1.195`
  - `A @ 151.101.65.195`
  - *(Firebase will provide the exact IPs — use those over these defaults)*
  - TXT record for ownership verification (Firebase-supplied)
  - Optional: `CNAME www → <project>.web.app`
- [ ] ☐ Wait for DNS propagation (up to 48h, usually < 1h)
- [ ] ☐ Verify HTTPS cert provisioned by Firebase
- [ ] ☐ Smoke test: hit custom domain, click through all pages, submit contact form
- [ ] ☐ Announce / update LinkedIn

## Phase 9 — Post-launch (optional)

- [ ] ☐ Add analytics (Plausible / Firebase Analytics — user choice)
- [ ] ☐ Set up GitHub Actions deploy on push to `main`
- [ ] ☐ Blog section (if desired) — Astro Content Collections
- [ ] ☐ Dark/light toggle (currently dark-only by design)

---

## Decisions log

Record decisions and their reasoning here so future-you knows why.

- **2026-04-28** — Stack: Astro + Tailwind + Firebase Hosting. Astro chosen over Next.js for simpler static output and smaller JS footprint; over plain HTML for component reuse.
- **TBD** — Contact form backend.
- **TBD** — Analytics provider.

## Open questions for the user

- Final site copy for the Home page (mock was truncated).
- Real project list with descriptions and links.
- Headshot or any photography to use.
- GitHub / LinkedIn / email URLs.
- Firebase project ID (will be set during Phase 7).
- Custom domain (apex `example.com` and/or `www.example.com`).
