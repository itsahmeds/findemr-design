---
name: FindEMR
# Values come from findemr.com as it rendered on 2026-12-07 (computed CSS, :root variables and the logo files).
# Values marked "derived" were not on the site; they fill gaps in the scale and can be changed.
colors:
  brand-orange: "#FB5614"          # logo "EMR" + heartbeat, primary buttons, hero headings
  brand-orange-bright: "#FF5A1F"   # nav call-to-action (--fnav-orange)
  brand-orange-deep: "#E84D15"     # hover / pressed (--fnav-orange-dk)
  brand-charcoal: "#2B2726"        # nav bar, dark heroes, icon tile (--fnav-bg)
  brand-charcoal-soft: "#35302F"   # raised surface on charcoal (--fnav-bg-soft)
  brand-ink: "#262626"             # dark logo, headings, footer
  brand-white: "#FFFFFF"
  brand-black: "#000000"           # one-colour print logo only
  brand-peach: "#FFF7F4"           # warm section background
  brand-peach-soft: "#FFF4EE"
  brand-peach-mid: "#FFF0EA"       # highlight panels, badges
  brand-mist: "#F0F1F4"            # cool section background
  brand-gray-50: "#F8F8F8"         # small tiles
  brand-star: "#FFA810"            # star ratings only
  surface: "#FFFFFF"
  surface-warm: "#FFF7F4"
  surface-cool: "#F0F1F4"
  surface-inverse: "#2B2726"
  surface-inverse-raised: "#35302F"
  on-surface: "#333333"            # body text
  on-surface-strong: "#262626"     # headings
  on-surface-muted: "#6F6966"      # captions, meta (--fnav-pmuted)
  on-surface-subtle: "#999999"     # placeholders
  inverse-on-surface: "#FFFFFF"
  inverse-on-surface-muted: "#D8D3D1"  # (--fnav-muted)
  outline: "#EBE7E5"               # card borders, dividers (--fnav-border)
  outline-strong: "#D0CECE"
  primary: "#FB5614"
  on-primary: "#FFFFFF"
  primary-hover: "#E84D15"
  primary-container: "#FFF0EA"
  on-primary-container: "#262626"
  error: "#D7261E"                 # derived
  on-error: "#FFFFFF"              # derived
typography:
  display-lg:            # derived: campaign / social headline
    fontFamily: Poppins
    fontSize: 64px
    fontWeight: "600"
    lineHeight: 70px
    letterSpacing: -0.01em
  display-md:            # derived
    fontFamily: Poppins
    fontSize: 48px
    fontWeight: "600"
    lineHeight: 56px
    letterSpacing: -0.01em
  headline-hero:         # site H1
    fontFamily: Open Sans
    fontSize: 40px
    fontWeight: "600"
    lineHeight: 48px
    letterSpacing: 0
  headline-lg:           # derived
    fontFamily: Open Sans
    fontSize: 32px
    fontWeight: "700"
    lineHeight: 40px
    letterSpacing: 0
  headline-md:           # site section H2
    fontFamily: Open Sans
    fontSize: 24px
    fontWeight: "700"
    lineHeight: 27px
    letterSpacing: 0
  headline-sm:           # site H2 on dark
    fontFamily: Open Sans
    fontSize: 20px
    fontWeight: "700"
    lineHeight: 27px
    letterSpacing: 0
  title-card:            # site card / vendor title
    fontFamily: Poppins
    fontSize: 18px
    fontWeight: "700"
    lineHeight: 22.5px
    letterSpacing: 0
  title-sm:              # site H4
    fontFamily: Poppins
    fontSize: 15px
    fontWeight: "700"
    lineHeight: 16.5px
    letterSpacing: 0
  body-lg:               # derived
    fontFamily: Open Sans
    fontSize: 18px
    fontWeight: "400"
    lineHeight: 30px
    letterSpacing: 0
  body-md:               # site body
    fontFamily: Open Sans
    fontSize: 16px
    fontWeight: "400"
    lineHeight: 27px
    letterSpacing: 0
  body-sm:               # derived
    fontFamily: Open Sans
    fontSize: 14px
    fontWeight: "400"
    lineHeight: 21px
    letterSpacing: 0
  caption:               # site meta text
    fontFamily: Open Sans
    fontSize: 12.5px
    fontWeight: "400"
    lineHeight: 17.5px
    letterSpacing: 0
  label-search:          # site "Go" button
    fontFamily: Open Sans
    fontSize: 22px
    fontWeight: "600"
    lineHeight: 24px
    letterSpacing: 0
  label-lg:              # site banner button
    fontFamily: Open Sans
    fontSize: 16px
    fontWeight: "400"
    lineHeight: 24px
    letterSpacing: 0
  label-md:              # site nav call-to-action
    fontFamily: Open Sans
    fontSize: 13px
    fontWeight: "400"
    lineHeight: 18px
    letterSpacing: 0
  label-caps:            # site vendor-program button
    fontFamily: Open Sans
    fontSize: 12px
    fontWeight: "400"
    lineHeight: 16px
    letterSpacing: 0.02em
    textTransform: uppercase
  logo-wordmark:         # outlined in the logo files; never typeset the logo
    fontFamily: Poppins
    fontWeight: "600"
    horizontalScale: 94%
spacing:                 # derived 8px scale; nav-height and search-height are measured
  unit: 8px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
  3xl: 64px
  4xl: 96px
  page-margin-mobile: 16px
  page-margin-desktop: 40px
  container-max: 1170px
  section-gap: 64px
  card-gap: 24px
  nav-height: 64px
  search-height: 60px
  button-height: 46px
rounded:
  none: 0px
  xs: 3px               # small tiles
  sm: 5px               # rectangular buttons
  md: 12px              # cards
  lg: 14px              # mega menu, panels
  xl: 24px              # derived: large feature panels
  pill: 999px           # buttons, search, badges
  tile: 22%             # icon tile corner (112px on 512px)
shadows:
  none: none
  nav: 0 2px 12px rgba(0, 0, 0, 0.35)
  menu: 0 22px 60px rgba(0, 0, 0, 0.22)
  card-hover: 0 12px 32px rgba(43, 39, 38, 0.12)   # derived
  input-inset: inset 0 1px 1px rgba(0, 0, 0, 0.075)
  button-inset: inset 0 1px 0 rgba(255, 255, 255, 0.2), 0 1px 2px rgba(0, 0, 0, 0.05)
elevation:
  level-0:
    shadow: "{shadows.none}"
  level-1:
    shadow: "{shadows.nav}"
  level-2:
    shadow: "{shadows.card-hover}"
  level-3:
    shadow: "{shadows.menu}"
motion:                 # derived
  duration-fast: 120ms
  duration-standard: 200ms
  duration-slow: 300ms
  easing-standard: cubic-bezier(0.2, 0, 0, 1)
  hover-lift: translateY(-2px)
iconography:
  category-icon-size: 50px
  category-icon-default: grey line icon
  category-icon-hover: "#FB5614"      # site swaps each category icon to an orange version on hover
  ui-icon-set: Font Awesome 4.4
  rating-color: "#FFA810"
components:
  page-shell:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
  nav-bar:
    backgroundColor: "{colors.brand-charcoal}"
    textColor: "{colors.inverse-on-surface}"
    height: "{spacing.nav-height}"
    shadow: "{shadows.nav}"
    logo: 1. Logos/SVG/FindEMR-logo-light.svg
  mega-menu:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.brand-charcoal}"
    rounded: "{rounded.lg}"
    shadow: "{shadows.menu}"
  dark-hero:
    backgroundColor: "{colors.brand-charcoal}"
    textColor: "{colors.inverse-on-surface}"
    headingColor: "{colors.brand-orange}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.pill}"
    height: "{spacing.button-height}"
    padding: 10px 20px
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
  button-nav-cta:
    backgroundColor: "{colors.brand-orange-bright}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.pill}"
    padding: 10px 16px
  button-secondary:     # derived
    backgroundColor: transparent
    textColor: "{colors.primary}"
    border: 2px solid {colors.primary}
    rounded: "{rounded.pill}"
    height: "{spacing.button-height}"
  search-field:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.brand-black}"
    typography: "{typography.body-md}"
    rounded: "{rounded.pill}"
    height: "{spacing.search-height}"
    padding: 0 24px 0 52px
    shadow: "{shadows.input-inset}"
  search-button:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-search}"
    rounded: "{rounded.pill}"
    height: "{spacing.search-height}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    border: 1px solid {colors.outline}
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  badge:                # derived
    backgroundColor: "{colors.primary-container}"
    textColor: "{colors.on-primary-container}"
    typography: "{typography.caption}"
    rounded: "{rounded.pill}"
    padding: 4px 10px
  rating:
    starColor: "{colors.brand-star}"
    emptyStarColor: "{colors.on-surface}"
  footer:
    backgroundColor: "{colors.brand-ink}"
    textColor: "#E2E2E2"
    padding: 40px 0 20px
  logo-mark-tile:
    backgroundColor: "{colors.brand-charcoal}"
    markColor: "{colors.brand-white}"
    accentColor: "{colors.brand-orange}"
    rounded: "{rounded.tile}"
---

## Brand & Style

FindEMR helps clinics and healthcare organisations choose the right EMR/EHR software. Its promise, taken from the homepage, is "We are here to help you choose the best EMR software." The identity should feel like a knowledgeable guide: helpful, clinically clean and warm, never pushy.

The visual signature is warm charcoal surfaces with a vivid orange signal. The logo shows a stethoscope whose chest piece is a magnifying glass, with a heartbeat line across it, so the mark literally says "finding medical software". Layouts are practical: a dark navigation bar, a big search field, card grids of vendors and categories, and orange calls to action.

## Colors

FindEMR Orange `#FB5614` is the brand signal. It colours "EMR" in the logo, the heartbeat line, primary buttons, the search button and hero headings. Orange Bright `#FF5A1F` is used for the navigation call-to-action, and Orange Deep `#E84D15` for hover and pressed states.

Charcoal `#2B2726` is the anchor: the navigation bar, dark hero areas and the icon tile. Ink `#262626` is used for the dark logo, headings on light backgrounds and the footer. Body text is `#333333` and muted text `#6F6966`.

Canvases are mostly white, with warm Peach `#FFF7F4` / `#FFF0EA` and cool Mist `#F0F1F4` section backgrounds. Star Amber `#FFA810` is reserved for star ratings. A balanced page is roughly 46% white and light neutrals, 30% charcoal and ink, 14% orange and 10% peach. Orange is for emphasis and action; it should rarely fill a whole screen.

## Typography

Open Sans is the website typeface: headings (600–800), body text, navigation, buttons and forms. Body copy is 16px on a 27px line in `#333333`.

Poppins is the brand typeface. The logo wordmark is Poppins SemiBold set at 94% width, and Poppins SemiBold/Bold suits display headlines, card titles, campaign graphics and social posts. Never retype the logo in Poppins; use the logo files, where the wordmark is already outlined.

## Logo

- The file suffix is the logo's own colour. Dark background → `-light`; light background → `-dark`.
- "Find" takes the base colour (white or ink); "EMR" and the heartbeat are always FindEMR Orange, except in the one-colour white and black versions.
- Clear space: at least the height of the "E" on every side. Minimum size: 120px (30mm) wide for the full logo, 16px (6mm) for the icon.
- Don't stretch, rotate, recolour, add effects, swap the Find/EMR colours or retype the wordmark.

## Layout & Spacing

The site uses a Bootstrap 12-column grid with a 1170px container and a 64px navigation bar. Use an 8px spacing scale for new work. Sections alternate white, peach and mist backgrounds, with charcoal reserved for the navigation, hero and footer.

## Shape Language

Interactive elements are pills: buttons, the search field and the search button. Cards use a 12px radius with a 1px `#EBE7E5` border; menus and panels use 14px. App icons and profile pictures use the charcoal tile with 22% rounded corners. The heartbeat line from the logo can be reused as a thin, low-opacity decorative band on covers and banners, as in the social templates.

## Elevation

Depth is light. The navigation bar has a soft shadow (`0 2px 12px rgba(0,0,0,.35)`), the mega menu a large diffuse one (`0 22px 60px rgba(0,0,0,.22)`). Cards are flat with a border; a small lift on hover is fine.

## Components

Primary buttons are orange pills with white text. There is one primary action per view, for example "Chat with a FindEMR Expert!" or "Talk to an Expert". The search field is a 60px white pill with an orange "Go" button. Vendor and category cards are white, bordered and use amber stars for ratings. The navigation is charcoal with the light logo, white links and an orange pill call-to-action.

## Iconography

Category icons are 50px line icons in grey that switch to an orange version on hover. UI icons come from Font Awesome. Keep icons simple so they don't compete with the stethoscope mark.

## Imagery

Use clinical and practice settings: physicians, front-desk staff and practice managers working with software. Prefer real workplaces over staged stock. On charcoal backgrounds, place images inside rounded cards rather than full-bleed.

## Accessibility

Measured contrast ratios (WCAG 2.1):

| Pair | Ratio | Use |
|---|---|---|
| White on Charcoal `#2B2726` | 14.8:1 | Any text |
| `#333333` on White | 12.6:1 | Any text |
| Muted `#6F6966` on White | 5.4:1 | Any text |
| Ink on Orange `#FB5614` | 4.6:1 | Any text |
| Orange on Charcoal | 4.5:1 | Any text (just passes) |
| White on Orange `#FB5614` | 3.3:1 | Large text only: 24px+, or 18.66px+ bold |
| Orange on White | 3.3:1 | Large text only (e.g. the 40px hero heading) |
| White on Orange Deep `#E84D15` | 3.8:1 | Large text only |
| Star Amber on White | 1.9:1 | Icons only, never text |

So button labels in white on orange should be at least 18.66px bold or 24px regular, or use Ink for smaller labels. Don't set small body links in orange. Keep touch targets at least 44px high.
