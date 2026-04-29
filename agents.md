# Agents Guide

Conventions for AI agents (and humans) working in this repo. Read this before making changes.

## What this project is

A static personal software portfolio built with **Astro + Tailwind CSS**, deployed to **Firebase Hosting** behind a custom domain registered at GoDaddy. Four pages: Home, Projects, Resume, Contact.

## Authoritative references

Always check these first:
1. [designsystem.md](designsystem.md) — tokens, components, voice. **Never hardcode hex colors or pixel sizes that have a token.**
2. [checkpoints.md](checkpoints.md) — phased plan and current progress. Update statuses as you complete work.
3. [tailwind.config.mjs](tailwind.config.mjs) — runtime source of truth for tokens.

If `designsystem.md` and `tailwind.config.mjs` disagree, the config wins for runtime, but flag the drift and update the doc.

## Stack

| Concern | Choice |
| --- | --- |
| Framework | Astro (static output) |
| Styling | Tailwind CSS via `@astrojs/tailwind` |
| Language | TypeScript (strict) |
| Deploy | Firebase Hosting (static `dist/`) |
| DNS | GoDaddy → Firebase A records |
| Node | 20+ |

No React/Vue/Svelte unless a future feature demands island interactivity. Default to `.astro` components.

## Project layout

```
src/
  layouts/BaseLayout.astro      # html shell, fonts, nav, footer
  components/                   # shared Astro components
    TopNav.astro
    Footer.astro
    ProjectCard.astro
    ContactForm.astro
  pages/                        # routes (file-based)
    index.astro                 # /
    projects.astro              # /projects
    resume.astro                # /resume
    contact.astro               # /contact
  styles/global.css             # Tailwind directives + base
public/                         # static assets, favicon, og images
firebase.json                   # hosting config
.firebaserc                     # firebase project alias
```

## Conventions

### Components
- One `.astro` file per component. Props typed with TypeScript at the top.
- Shared layout via `BaseLayout.astro`. Pages set `title` and `activeNav` props.
- Don't duplicate nav/footer markup across pages — use the layout.

### Tailwind
- Use semantic tokens: `bg-surface-container`, `text-on-surface`, not `bg-[#122131]`.
- Use spacing tokens: `p-stack-md`, `gap-gutter`, not `p-4`.
- Arbitrary values (`text-[20px]`, `w-[95%]`) are fine when no token applies, but check first.
- If you find yourself reusing the same long class string, extract a component.

### Images
- The mocks reference Google AIDA placeholder URLs. **Replace these** with real assets in `public/images/` before launch. Track in checkpoints.
- Use `<img>` with explicit `width`/`height` to prevent CLS. Astro's `<Image>` from `astro:assets` is preferred for local files.

### Fonts
- Loaded from Google Fonts (Manrope, Inter, Space Grotesk, Material Symbols Outlined) in `BaseLayout.astro`.
- Preconnect to `fonts.googleapis.com` and `fonts.gstatic.com`.

### Accessibility
- Every `<img>` needs meaningful `alt`. The mocks use `data-alt` — convert to real `alt` during port.
- Maintain heading hierarchy: one `h1` per page, nest `h2`/`h3` correctly.
- Form inputs need labels (visually or via `aria-label`).
- Respect `prefers-reduced-motion` for `animate-pulse`.

### Dark mode
- Site is dark-only (`<html class="dark">` is permanent). Don't add light-mode variants.

## Working with Firebase

- Build output goes to `dist/` (Astro default). Firebase serves from there.
- Local preview: `npm run build && firebase emulators:start --only hosting`.
- Deploy: `firebase deploy --only hosting`.
- **Never** commit `.firebase/` cache or service-account keys.

## Working with GoDaddy DNS

- Configured once during launch. See [checkpoints.md](checkpoints.md) → "Domain & Launch" phase for the exact A records and TXT verification steps.
- If you change the custom domain, update both Firebase Hosting and GoDaddy DNS.

## Definition of done

A change is done when:
- [ ] `npm run build` succeeds with no warnings.
- [ ] `npm run dev` renders the affected pages without console errors.
- [ ] Tokens used are from the design system (no stray hex codes).
- [ ] Nav active state is correct on the affected page.
- [ ] Mobile (sm), tablet (md), and desktop (lg) layouts all hold up.
- [ ] [checkpoints.md](checkpoints.md) is updated.

## What not to do

- Don't add a CSS-in-JS library, styled-components, or Sass. Tailwind only.
- Don't pull in jQuery, Bootstrap, or other UI libs.
- Don't add analytics, tracking, or third-party scripts without asking.
- Don't introduce SSR or server functions — this is a static site.
- Don't commit secrets, API keys, or `.env` files.
- Don't refactor the design system without updating both `designsystem.md` and `tailwind.config.mjs`.
