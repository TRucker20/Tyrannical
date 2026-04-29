# Design System

Source of truth for tokens, components, and visual conventions. Mirrors the values configured in [tailwind.config.mjs](tailwind.config.mjs) — keep them in sync.

## Brand

Dark, technical aesthetic. Deep navy canvas with a single high-energy lime accent and a cool cyan secondary. Borrowed conventions from terminal/IDE UIs (monospace labels, "//" comments, code-style chips). Generous whitespace. Subtle texture (dot matrix, radial grids).

## Color Tokens

Material 3-style role-based palette. Reference colors by **role**, never by hex.

### Surfaces
| Token | Hex | Usage |
| --- | --- | --- |
| `background` / `surface` | `#051424` | Page background |
| `surface-container-lowest` | `#010f1f` | Deepest insets (cert cards) |
| `surface-container-low` | `#0d1c2d` | Social tiles, low-emphasis cards |
| `surface-container` | `#122131` | Primary card surface |
| `surface-container-high` | `#1c2b3c` | Elevated cards (availability) |
| `surface-container-highest` | `#273647` | Top elevation, image placeholders |
| `surface-bright` | `#2c3a4c` | — |
| `primary-container` | `#0f172a` | CTA button base, philosophy callout |

### Content
| Token | Hex | Usage |
| --- | --- | --- |
| `on-background` / `on-surface` | `#d4e4fa` | Body text |
| `on-surface-variant` | `#c6c6cd` | Secondary body text |
| `on-primary-container` | `#798098` | Form labels, muted captions |
| `outline` | `#909097` | High-contrast borders (rare) |
| `outline-variant` | `#45464d` | Default card/input borders |

### Accents
| Token | Hex | Usage |
| --- | --- | --- |
| `secondary` | `#a4d64c` | **Primary accent.** CTAs, active state, status dot, slashes, pull-quotes |
| `on-secondary` | `#233600` | Text on lime buttons |
| `secondary-container` | `#719e13` | — |
| `tertiary` | `#7bd0ff` | Cyan accents (cert borders, footer hover) |
| `on-tertiary-container` | `#008abb` | Section eyebrows, italic technical text |
| `error` | `#ffb4ab` | Errors |

### Selection
- Text selection: `bg-secondary/30` background, `text-secondary` foreground.

## Typography

Three families, each with a clear role.

| Family | Usage | Tailwind class |
| --- | --- | --- |
| **Manrope** (700/800) | Headings (`h1`, `h2`, card titles) | `font-h1`, `font-h2` |
| **Inter** (400/500) | Body copy | `font-body-md`, `font-body-lg` |
| **Space Grotesk** (500/600) | Labels, code chips, technical strings, button text | `font-label-caps`, `font-code-sm` |

### Type Scale
| Token | Size / LH / Weight / Tracking |
| --- | --- |
| `text-h1` | 48 / 1.1 / 800 / -0.02em |
| `text-h2` | 32 / 1.2 / 700 / -0.01em |
| `text-body-lg` | 18 / 1.6 / 400 |
| `text-body-md` | 16 / 1.6 / 400 |
| `text-code-sm` | 14 / 1.4 / 500 |
| `text-label-caps` | 12 / 1.0 / 600 / 0.1em UPPERCASE |

`label-caps` is always uppercase with wide tracking — used for eyebrows ("CONNECT", "LOCATION", "FEATURED") and metadata.

## Spacing

8px base grid. Use named tokens, not raw values.

| Token | Value | Usage |
| --- | --- | --- |
| `stack-sm` | 4px | Tight gaps inside compact elements |
| `stack-md` | 16px | Default vertical rhythm inside a card |
| `stack-lg` | 32px | Card padding, between header/content |
| `gutter` | 24px | Grid column gaps |
| `section-padding` | 80px | Page section vertical padding |
| `container-max` | 1280px | Max content width (`max-w-7xl` is fine) |

## Radii

Intentionally low. The aesthetic is technical, not soft.

| Token | Value | Usage |
| --- | --- | --- |
| `rounded` (DEFAULT) | 0.125rem (2px) | Most elements |
| `rounded-lg` | 0.25rem (4px) | Cards, buttons |
| `rounded-xl` | 0.5rem (8px) | Rare emphasis |
| `rounded-full` | 0.75rem | Status dots only (uses `rounded-full` Tailwind shortcut) |

## Layout

- **Container**: `max-w-7xl mx-auto`. Horizontal padding `px-6 lg:px-12`.
- **Top nav**: Fixed, 64px tall, blurred slate-950/80 backdrop, bottom border `slate-800/50`. Active nav link: lime underline (`border-b-2 border-lime-400`).
- **Hero header pattern**: `border-l-4 border-secondary pl-6` with eyebrow + h1.
- **Bento grids**: 12-col grid (`lg:grid-cols-12`) with asymmetric col spans (e.g., 8/4, 7/5).
- **Footer**: Slate-950 bg, top border `slate-800/50`, `text-slate-500` links hover to `cyan-400`.

## Components & Patterns

### Cards
- Background: `surface-container` (default), `surface-container-low` (low emphasis), `surface-container-high` (elevated).
- Border: `border border-outline-variant`.
- Hover: `hover:border-secondary transition-colors duration-300`.
- Padding: `p-stack-md` or `p-stack-lg`.

### Buttons
- **Primary CTA**: `bg-secondary text-on-secondary px-8 py-4 font-bold rounded`. Hover glow: `hover:shadow-[0_0_20px_rgba(164,214,76,0.3)]`. Active: `active:scale-95`.
- **Secondary (nav)**: `bg-primary-container border border-secondary text-secondary px-5 py-2`. Hover fills with secondary.
- Button labels are usually `UPPERCASE_SNAKE` ("EXECUTE_MESSAGE", "START A PROJECT") — leans into the terminal voice.

### Form fields
- Underline-only inputs. `bg-transparent border-0 border-b border-outline-variant focus:border-secondary focus:ring-0`.
- Labels are `font-label-caps text-on-primary-container` above the field.

### Tags / chips
- `font-code-sm px-3 py-1 border border-outline-variant text-primary` — for tech stack ("Go", "K8s", "Rust").
- Small variant: `text-[11px] px-2 py-0.5`.

### Timeline (resume)
- Vertical line: `before:absolute before:left-0 before:top-2 before:bottom-0 before:w-px before:bg-outline-variant`.
- Active dot: `bg-secondary` with `shadow-[0_0_10px_rgba(164,214,76,0.5)]` glow.
- Inactive dot: `bg-outline-variant`.

### Status dot
- Live indicator: `w-3 h-3 bg-secondary rounded-full animate-pulse shadow-[0_0_10px_#a4d64c]`.

### Slash bullets
- Replace `<ul>` markers with a `<span class="text-secondary">/</span>` for technical lists.

### Decorative
- `dot-matrix`: `radial-gradient(circle, #334155 1px, transparent 1px) 20px 20px` — used on availability card.
- `grid-bg`: `radial-gradient(circle at 1px 1px, rgba(51,65,85,0.1) 1px, transparent 0) 24px 24px` — page-level texture.
- `grid-reveal`: same dot grid + linear-gradient mask top/bottom — used as fixed background.

### Imagery
- Photography rendered `grayscale group-hover:grayscale-0` on project cards.
- Use Material Symbols Outlined for iconography. Default weight 400; size via `text-[Npx]`.

## Icon Library

Material Symbols Outlined (Google Fonts). Common icons used: `terminal`, `send`, `work`, `school`, `verified`, `check_circle`, `code`, `database`, `open_in_new`.

## Voice

Technical but human. Section headers say "Initialize Contact" not "Send a Message". Pull-quotes feel like commit messages. Use `//` for inline philosophy comments. Avoid corporate filler.

## Accessibility Targets

- All text on `background` / surface containers must clear WCAG AA (verified for `on-surface` `#d4e4fa` on `#051424`).
- Don't rely on lime-on-dark as the only signal — pair with text or icon.
- Focus states: visible `focus:border-secondary` on inputs. Add `focus-visible` rings on buttons (TODO during implementation).
- Animation: respect `prefers-reduced-motion` for the `animate-pulse` status dot.
