# FindEMR — Brand & Design System

The single source of truth for the **FindEMR** visual identity: logos, fonts, color tokens, favicons, social templates and the brand guidelines.

If you only read one machine-readable file, read **[`DESIGN.md`](./DESIGN.md)**. It holds every design token (colors, typography, spacing, radii, shadows, components) as structured YAML, plus usage rules in prose.

- **Brand:** FindEMR helps clinics and healthcare organisations choose the right EMR/EHR software. *"We are here to help you choose the best EMR software."*
- **Signature:** warm **charcoal** surfaces and a vivid **orange** signal. The mark is a stethoscope whose chest piece is a magnifying glass, with a heartbeat line across it.
- **Guidelines version:** v1.0, December 2026 (see `Brand Guidelines/`).

---

## Quick reference

### Core colors
| Token | Hex | Role |
|---|---|---|
| FindEMR Orange | `#FB5614` | Signal. Logo "EMR" and heartbeat, primary buttons, search button, hero headings. |
| Orange Bright | `#FF5A1F` | Navigation call-to-action. |
| Orange Deep | `#E84D15` | Hover and pressed states. |
| Charcoal | `#2B2726` | Anchor. Navigation bar, dark heroes, icon tile. |
| Ink | `#262626` | Dark logo, headings, footer. |
| White | `#FFFFFF` | Main canvas, cards. |
| Peach | `#FFF7F4` / `#FFF0EA` | Warm section backgrounds, highlight panels. |
| Mist | `#F0F1F4` | Cool section background. |
| Star Amber | `#FFA810` | Star ratings only. |

Text: body `#333333`, muted `#6F6966`, borders `#EBE7E5`. Recommended balance: **~46% white and light neutrals, 30% charcoal/ink, 14% orange, 10% peach.**

### Typography
- **Open Sans**: the website typeface. Headings 600–800, body 400 at 16px/27px.
- **Poppins**: the brand typeface. The logo wordmark is Poppins SemiBold at 94% width. Use SemiBold/Bold for display headlines, card titles and social graphics.
- Files: `5. Fonts/Poppins,Open_Sans/` (static `.ttf` for Poppins; variable + static `.ttf` for Open Sans; both OFL).

### Logo in one line
Use the **full logo** (mark + wordmark) by default. On **dark** backgrounds use the **light** logo; on **light** backgrounds use the **dark** logo. "EMR" and the heartbeat are always orange in the two-colour versions.

---

## Repository map

```
findemr-design/
├── DESIGN.md                  ← AUTHORITATIVE design tokens (YAML) + usage prose
├── README.md                  ← this file
├── AGENTS.md                  ← guide for AI agents working with this repo
├── llms.txt                   ← short machine index (llmstxt.org format)
│
├── 1. Logos/                  ← every logo and mark (SVG, PNG, WEBP)
│   ├── SVG/                    full logos
│   │   ├── FindEMR-logo-light.svg   white "Find" + orange "EMR" → use on DARK backgrounds
│   │   ├── FindEMR-logo-dark.svg    ink "Find" + orange "EMR"   → use on LIGHT backgrounds
│   │   ├── Type/               wordmark only (no mark), light & dark
│   │   ├── Mono/               one-colour logo, white & black
│   │   └── Favicon/            favicon-scale marks (tile + transparent)
│   ├── PNG/                    raster copies of the above (logos 1600px wide)
│   ├── WEBP/                   web raster copies
│   └── Icon/                  ← the MARK only (no wordmark), 512px SVG + 1024px PNG
│       ├── SVG/                Primary (charcoal tile), Primary-orange, Mark, Mark-light, Black, White
│       └── PNG/
│
├── 4. Social Media/           ← LinkedIn / Facebook / YouTube covers (dark + light) and profile pictures
├── 5. Fonts/                  ← Poppins + Open Sans (.ttf, OFL)
│   └── Poppins,Open_Sans/
├── 6. Favicon/                ← ready-to-ship favicon set + install snippet
│   ├── favicon/                .ico, .svg, PNGs, site.webmanifest
│   └── favicon-code.txt        <head> install snippet
│
└── Brand Guidelines/          ← brand book v1.0
    ├── FindEMR Brand Identity Guidelines v1.0.pdf
    ├── page-01.png … page-14.png
    └── source/brand-guidelines.html   editable source of the PDF
```

---

## 1. Logos

### Full logo — `1. Logos/SVG/`
| File | Logo colour | Use on |
|---|---|---|
| `FindEMR-logo-light.svg` | White "Find" + mark, orange "EMR" + heartbeat | Charcoal, dark photos with a scrim |
| `FindEMR-logo-dark.svg` | Ink "Find" + mark, orange "EMR" + heartbeat | White, peach, mist |

(Also in `1. Logos/PNG/` and `1. Logos/WEBP/`.)

### Wordmark only — `1. Logos/SVG/Type/`
`FindEMR-logotype-light.svg` / `FindEMR-logotype-dark.svg`. Use when the mark is shown separately or space is tight.

### One colour — `1. Logos/SVG/Mono/`
`FindEMR-logo-white.svg` (e.g. on orange) and `FindEMR-logo-black.svg` (one-colour print).

### Mark only (the icon) — `1. Logos/Icon/SVG/`
| File | What it is |
|---|---|
| `Primary.svg` | **Primary** app icon: charcoal rounded tile, white stethoscope, orange heartbeat |
| `Primary-orange.svg` | Orange tile, white stethoscope, charcoal heartbeat |
| `Mark.svg` | Ink stethoscope + orange heartbeat on transparent (the current findemr.com favicon style) |
| `Mark-light.svg` | White stethoscope + orange heartbeat on transparent, for dark backgrounds |
| `Black.svg` / `White.svg` | One-colour marks |

### Favicon-scale marks — `1. Logos/SVG/Favicon/`
`FindEMR-fav-icon.svg` (charcoal tile) and `FindEMR-fav-icon-transparent.svg`.

### Logo rules
- ✅ Keep clear space equal to the height of the "E" on every side.
- ✅ Minimum size: 120px / 30mm wide for the full logo, 16px / 6mm for the icon.
- ✅ "EMR" and the heartbeat stay orange in the two-colour versions.
- ❌ Don't stretch, rotate, recolour, or add shadows or glows.
- ❌ Don't put the dark logo on a dark background, or the light logo on a light one.
- ❌ Don't retype the wordmark in any font.

---

## 2. Typography

| Family | Use | Weights | Location |
|---|---|---|---|
| **Open Sans** | Website headings, body, navigation, buttons, forms | 400 / 600 / 700 / 800 | `5. Fonts/Poppins,Open_Sans/Open_Sans/` |
| **Poppins** | Logo wordmark, display headlines, card titles, social graphics | 600 / 700 | `5. Fonts/Poppins,Open_Sans/Poppins/` |

Both are SIL **Open Font License** (`OFL.txt` in each folder).

Web (Google Fonts) equivalent:
```html
<link href="https://fonts.googleapis.com/css2?family=Open+Sans:ital,wght@0,400;0,600;0,700;0,800;1,400&family=Poppins:wght@500;600;700&display=swap" rel="stylesheet">
```
```css
--font-body:    'Open Sans', sans-serif;  /* site headings, body, UI */
--font-display: 'Poppins', sans-serif;    /* brand headlines, card titles */
```

The full type scale (sizes, line heights, weights) is in [`DESIGN.md`](./DESIGN.md).

---

## 3. Colors

The core palette is in the Quick reference above; the full role-based token set is in [`DESIGN.md`](./DESIGN.md). Principles:

- **Charcoal is the anchor; orange is the signal.** Orange is for emphasis and action, not full-screen backgrounds.
- Canvases are white, with peach (warm) and mist (cool) section backgrounds.
- **Contrast:** white on charcoal (14.8:1) and ink on orange (4.6:1) work for any text. White on orange is 3.3:1, so use it only for large or bold text (24px, or 18.66px bold). Amber is for star icons only.

---

## 4. Favicon

`6. Favicon/favicon/` is a ready-to-ship set made from the charcoal tile: `favicon.ico` (16/32/48), `favicon.svg`, `favicon-96x96.png`, `apple-touch-icon.png` (180), `web-app-manifest-192x192.png` / `-512x512.png` (maskable) and `site.webmanifest` (name "FindEMR", theme `#2B2726`).

Install snippet (`6. Favicon/favicon-code.txt`):
```html
<link rel="icon" type="image/png" href="/favicon-96x96.png" sizes="96x96" />
<link rel="icon" type="image/svg+xml" href="/favicon.svg" />
<link rel="shortcut icon" href="/favicon.ico" />
<link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png" />
<link rel="manifest" href="/site.webmanifest" />
<meta name="theme-color" content="#2B2726" />
```

---

## 5. Social media

`4. Social Media/` holds platform-sized exports, each in dark (charcoal) and light (peach):
- **LinkedIn**: company cover 1128×191, personal cover 1584×396, `Profile 1000x1000`.
- **Facebook**: cover 1640×624 (content centred for the mobile crop), profile 1000 and 168.
- **YouTube**: channel art 2560×1440 (logo and message inside the 1546×423 safe area), profile 1000.

The covers use the homepage line "We are here to help you choose the best EMR software" and a faint heartbeat band built from the logo's own heartbeat line.

---

## Brand guidelines

The brand book is in `Brand Guidelines/`:
- `FindEMR Brand Identity Guidelines v1.0.pdf`: the document (14 pages, 1920×1080).
- `page-01.png … page-14.png`: one image per page.
- `source/brand-guidelines.html`: the editable source. It loads the fonts and logos from this repo by relative path.

Section order: **01 Brand → 02 Logo** (primary logo, clear space, versions, misuse) **→ 03 Color → 04 Typography → 05 Interface elements → 06 Applications.**

---

## Using these assets

- **Web / app:** embed the SVG logos inline or with `<img>`, load Open Sans + Poppins, and take every value from the [`DESIGN.md`](./DESIGN.md) tokens.
- **Figma / design tools:** import the SVGs and `.ttf` fonts, and mirror the token names from `DESIGN.md`.
- **Decks / docs:** `FindEMR-logo-light.svg` on dark slides, `FindEMR-logo-dark.svg` on light slides, orange for emphasis only.

---

## For AI agents / LLMs

1. **[`DESIGN.md`](./DESIGN.md)**: authoritative tokens. Treat its YAML front matter as the design system. Don't invent colors, type or spacing.
2. **[`AGENTS.md`](./AGENTS.md)**: "if you need X, use file Y" + hard rules.
3. **[`llms.txt`](./llms.txt)**: short link index of every key file.

Hard rule for picking a logo: the `-light` / `-dark` suffix is the **logo's own colour**. Dark background → `-light` file; light background → `-dark` file.

---

## How this kit was made / notes

- **No original vector logo was found.** findemr.com only serves the logo as small PNGs (`emr-logo-final-trans.png`, 260×60), and no SVG/AI source turned up in SharePoint. The SVGs here are a **vector redraw**: the mark was fitted to the live PNG shape by shape, and the wordmark is Poppins SemiBold at 94% width, which matches the live letterforms. Side by side with the live logo they line up closely, but if the designer's original files exist, they should replace these.
- **Colors and type were measured from findemr.com** (computed CSS and `:root` variables) on 2026-12-07. Tokens marked *derived* in `DESIGN.md` fill gaps in the scale and weren't on the site.
- **New in this kit:** the charcoal tile icon, the favicon set, the social covers and the brand book. These are new designs built from the existing logo and palette. The live site still uses the transparent `Mark.svg` style favicon.
- Folder names contain spaces and leading numbers. Quote them in shells (`"1. Logos"`) and percent-encode them in URLs (`1.%20Logos`).

---

## License

- **Fonts** (Poppins, Open Sans): SIL Open Font License; see `OFL.txt` in each font folder.
- **FindEMR logos, marks and brand assets:** proprietary © FindEMR. Internal and authorised use only; don't redistribute or use them to imply endorsement.
