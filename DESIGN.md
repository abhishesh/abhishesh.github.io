# Design System — abhishesh.com

Personal portfolio for Abhishesh Sharma. Spacious, typographic, multi-theme static site built with Astro and self-hosted **Fustat Variable**.

---

## Philosophy

- **Less but better.** Every element earns its place.
- **Zero-JS core.** All content, navigation, and deep links work without JavaScript; client JS is limited to optional theme persistence.
- **Multi-theme native.** Eight curated palettes (`dark`, `light`, `solarized`, `dracula`, `nord`, `monokai`, `catppuccin`, `retro`) with WCAG AA contrast across surfaces.
- **Accessible by default.** Semantic landmarks, skip link, 40–44px touch targets, visible focus indicators, and `prefers-reduced-motion` support.

---

## Two Designs

A small header switch (`role="switch"`) sets `data-design` on `<html>` between `classic` (default, everything below) and `poster`; the choice persists in `localStorage` under `design`. Both share the same markup and content.

**Poster** (`src/styles/poster.css`) replaces layout as well as colour:

- **Colour planes.** Every section owns one flat, full-bleed colour, reused by its index row, navigation tab, and dedicated page. The eight classic palettes do not apply, so the appearance select is hidden.
- **Type.** `'Archivo Variable'` (width axis): 62% width, heavy, uppercase display; normal width for prose.
- **Layout.** The bento grid becomes full-width index rows. The dock becomes a left rail of colour tabs, or a bottom strip under `1000px`.
- **Shape.** No radii, shadows, or glows. Filled boxes are links; outlined boxes are not.

A new section needs a colour plane in `poster.css`.

---

## Color Tokens

All colors are CSS custom properties on `:root` (`dark` default) and `[data-theme="<name>"]` on `<html>`, defined in `src/styles/global.css`.

| Token | Role |
|---|---|
| `--bg` | Page background and `<meta name="theme-color">` |
| `--surface` | Cards, tables, badges, floating dock, pills |
| `--surface-hover` | Interactive hover and active navigation surface |
| `--fg` | Primary text, headings, table headers |
| `--muted` | Body prose, secondary labels, table cells |
| `--border` | `1px` dividers, card borders, keycap shadows |
| `--accent` | Interactive highlights, markers, eyebrows, focus rings |
| `--glow` | Subtle ambient radial gradients (`.hero-glow`, featured bento cards, project art) |

### Theme Palettes

| Theme | `color-scheme` | `--bg` | `--surface` | `--surface-hover` | `--fg` | `--muted` | `--border` | `--accent` |
|---|---|---|---|---|---|---|---|---|
| **Dark** (default) | `dark` | `#090b0c` | `#111517` | `#19201e` | `#edf1ef` | `#a2ada8` | `#2a3430` | `#64e6b1` |
| **Light** | `light` | `#fafcfb` | `#f0f4f2` | `#e3ece7` | `#16231d` | `#506158` | `#cbd8d0` | `#087348` |
| **Solarized** | `light` | `#fdf6e3` | `#eee8d5` | `#e5deca` | `#435b62` | `#536970` | `#c8bea2` | `#0d6b65` |
| **Dracula** | `dark` | `#282a36` | `#303341` | `#383c4c` | `#f8f8f2` | `#c3bed0` | `#6272a4` | `#ff79c6` |
| **Nord** | `dark` | `#2e3440` | `#3b4252` | `#434c5e` | `#eceff4` | `#c1ccda` | `#65748c` | `#8fc6d6` |
| **Monokai** | `dark` | `#272822` | `#32332b` | `#3e3d32` | `#f8f8f2` | `#c3c3b7` | `#75715e` | `#a6e22e` |
| **Catppuccin** | `dark` | `#1e1e2e` | `#28283b` | `#313244` | `#cdd6f4` | `#a6adc8` | `#585b70` | `#cba6f7` |
| **Retro** | `dark` | `#0a0a0a` | `#111111` | `#1a1a1a` | `#33ff33` | `#81c981` | `#386238` | `#33ff33` |

All combinations of `--fg`, `--muted`, and `--accent` against `--bg`, `--surface`, and `--surface-hover` maintain a contrast ratio ≥ 4.5:1 (WCAG AA).

---

## Typography

- **Primary Font:** `'Fustat Variable', system-ui, sans-serif` (self-hosted via `@fontsource-variable/fustat`).
- **Monospace Accent:** `ui-monospace, monospace` (used for `.eyebrow`, `.explore-key`, and `.project-art` formula).
- **Base Size & Line Height:** `17px` (`16px` on mobile), `line-height: 1.7`.

### Scale

| Role | Size | Weight | Tracking |
|---|---|---|---|
| Page H1 (`.page-heading h1`) | `clamp(2.5rem, 6vw, 4.7rem)` | 650 | `-0.04em` |
| Hero H1 (`.hero h1`) | `clamp(2.3rem, 5.3vw, 4.1rem)` | 650 | `-0.04em` |
| Hero Subtitle (`.hero-subtitle`) | `clamp(2rem, 4.8vw, 3.7rem)` | 550 | `-0.05em` |
| Section H2 (`h2`) | `clamp(1.8rem, 4vw, 2.7rem)` | 650 | `-0.04em` |
| Card / Sub-section H3 (`h3`) | `1.45rem` | 650 | `-0.04em` |
| Eyebrow / H4 (`.subsection-title`, `h4`) | `0.85rem` | 650 | `0.08em` (uppercase) |
| Small Eyebrow (`.eyebrow`) | `0.7rem` | 400 | `0.15em` (uppercase, monospace) |

---

## Layout & Components

- **Container (`.shell`):** `width: min(100% - 6rem, 1120px)` (`calc(100% - 2rem)` under `640px`).
- **Header (`.site-header`):** Wordmark + pill-styled `<select id="theme-select">` switcher that updates `data-theme`, `localStorage`, and `<meta name="theme-color">`.
- **Hero (`.hero`):** Ambient `--glow` backdrop, status `.badge`, display typography, and skewed tactile `.keycap` social/explore links.
- **Bento Grid (`.bento-grid`):** 4-column grid (`2` columns under `1000px`) linking to dedicated section routes (`/about/`, `/photography/`, `/audiophile/`, `/coffee/`, `/perfumes/`, `/desk-setup/`, `/travel/`, `/projects/`).
- **Responsive Tables (`.sound-summary`, `.photo-equipment`, `.gear-table`):** Standard horizontal tables on desktop; automatically transform into stacked, `data-label`-prefixed cards under `640px`.
- **Floating Dock (`.dock`):** Fixed bottom navigation pill with `backdrop-filter: blur(12px)` and active route highlighting (`aria-current="page"`).
