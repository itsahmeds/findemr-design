# AGENTS.md — guide for AI agents working with the FindEMR brand repo

This file tells automated agents (Claude, Cursor, Copilot, etc.) how to apply the **FindEMR** brand correctly without guessing. Humans: see [`README.md`](./README.md).

## What this repo is
The FindEMR brand kit: design tokens, logos, fonts, favicons, social templates and the v1.0 brand guidelines. It is an **asset + spec** repo; there is nothing to build, lint or test.

## Source of truth (read in this order)
1. **`DESIGN.md`**: authoritative tokens as YAML (colors, typography, spacing, radii, shadows, components) + prose rules. Use these values exactly. **Never invent values.**
2. **`README.md`**: human-facing map and usage.
3. **`Brand Guidelines/` PDF + `page-XX.png`**: the brand book (clear space, misuse, applications).

## "If you need X, use Y"
| You need… | Use… |
|---|---|
| Any color / type / spacing / radius value | `DESIGN.md` (don't hardcode unlisted values) |
| Logo on a **dark** background | `1. Logos/SVG/FindEMR-logo-light.svg` |
| Logo on a **light** background | `1. Logos/SVG/FindEMR-logo-dark.svg` |
| Wordmark only (no mark) | `1. Logos/SVG/Type/FindEMR-logotype-{light,dark}.svg` |
| One-colour logo | `1. Logos/SVG/Mono/FindEMR-logo-{white,black}.svg` |
| App icon / profile picture | `1. Logos/Icon/SVG/Primary.svg` (charcoal tile) |
| Just the mark on a transparent background | `1. Logos/Icon/SVG/Mark.svg` (light bg) or `Mark-light.svg` (dark bg) |
| Website headings, body, UI font | **Open Sans**: `5. Fonts/Poppins,Open_Sans/Open_Sans/` |
| Display / campaign headline font | **Poppins** 600–700: `5. Fonts/Poppins,Open_Sans/Poppins/` |
| Favicon files + install code | `6. Favicon/favicon/` + `6. Favicon/favicon-code.txt` |
| Social cover / profile images | `4. Social Media/` |

## Hard rules
- **The logo suffix is the logo's own colour, not the background.** Dark background → `-light` file; light background → `-dark` file. Don't flip it.
- **"EMR" and the heartbeat are always FindEMR Orange `#FB5614`** in the two-colour logos. Don't swap the Find/EMR colours.
- **Orange is a signal, not a background.** Use it for CTAs, the search button, hero headings and accents. Charcoal `#2B2726` is the anchor surface.
- **Contrast:** white on orange is only 3.3:1, so white text on orange must be large (24px, or 18.66px bold). For smaller labels on orange use Ink `#262626`. Never use amber `#FFA810` for text.
- **Type:** Open Sans for the website (headings 600–800, body 400). Poppins for brand display text. Never retype the logo; use the files.
- **Don't recolour, distort, rotate or rebuild the logo or mark**, and don't add shadows or glows.
- Prefer **SVG** assets; PNG/WEBP are fallbacks.

## Gotchas
- The logo SVGs are a **vector redraw** of the live PNG logo (no original vector source was found). If a designer supplies originals, replace these files and keep the same names.
- The live findemr.com favicon is the transparent `Mark.svg` style; the favicon set in `6. Favicon/` uses the new charcoal tile.
- Folder names contain spaces, commas and leading numbers (`"1. Logos"`, `"5. Fonts/Poppins,Open_Sans"`). Quote them in shells and percent-encode them in URLs.

## Conventions if you contribute
- Don't rename or move asset files; external links may depend on exact paths.
- Keep `DESIGN.md`, `README.md`, this file and `llms.txt` consistent when tokens change.
- If you edit `Brand Guidelines/source/brand-guidelines.html`, re-export the PDF and the `page-XX.png` files.
