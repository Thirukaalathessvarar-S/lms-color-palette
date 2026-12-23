---
name: lms-color-palette
description: Mandatory colour rules for the LMS project. Load before writing or changing any UI, CSS, Tailwind class, SVG, image overlay or design token. Only the hex values listed here may be used. White and black are banned.
---

# LMS colour palette (strict)

The approved palette is in `palette.png` in this folder. This file and that image are the only source of truth for colour in the LMS. If a colour is not listed below, it is not allowed.

## Rule 1: Only these hex values

### Brand colours
| Role | Name | Hex | Use for |
|---|---|---|---|
| Primary | Leaf green | `#5E8C31` | Main buttons, active states, icons. Never a section background |
| Secondary | Slate blue | `#3A5A7A` | Second buttons, links, and the background of every highlight section |
| Accent | Mustard yellow | `#E0B23A` | Small badges ("New", "Popular"), star ratings, tiny highlights only |
| Text | Slate grey | `#56677A` | Default body text |
| Soft surface | Sage stone | `#A7B8B3` | Small contained blocks only: stats box, tags, info cards. Never a section background |
| Background | Cream | `#F6F1E8` | Page background (the floor behind everything) |
| Extra | Teak brown | `#8A5A3B` | Logo and icons only |

### Text shades
| Role | Hex |
|---|---|
| Headline | `#1F2D3D` |
| Sub-headline | `#4A7A26` |
| Paragraph | `#56677A` |
| Caption / small text | `#7A8792` |
| Link | `#3A5A7A` |
| Text on dark backgrounds (green, slate blue, headline slate) | `#F6F1E8` (cream) |

## Rule 2: Banned colours

- **No white.** Never use `#FFFFFF`, `#FFF`, `white`, `rgb(255,255,255)`, `bg-white`, `text-white`, or any near-white not listed above. Use cream `#F6F1E8` instead.
- **No black.** Never use `#000000`, `#000`, `black`, `rgb(0,0,0)`, `bg-black`, `text-black`, or any near-black not listed above. Use headline slate `#1F2D3D` instead.
- **No orange.** No orange or orange-red of any shade.
- **No other colours.** No Tailwind default palette colours (`gray-*`, `blue-*`, `green-*` and so on), no named CSS colours, no extra greys, no made-up tints or shades.

## Rule 3: No variations

- Do not lighten, darken, tint or mix the palette colours.
- Do not use opacity, `rgba()`, `color-mix()` or alpha hex (such as `#5E8C3180`) to make a new shade.
- Borders, dividers and shadows must also use palette hex values. For shadows, use headline slate `#1F2D3D` only if a shadow is needed at all.

## Rule 4: Backgrounds (which one, when)

Only these four backgrounds exist. Pick by what the area is for.

| Background | Hex | Use it for | Text on it | Never use it for |
|---|---|---|---|---|
| Cream | `#F6F1E8` | The page itself. Default behind every section, header area, forms, modals, dashboards | Headline `#1F2D3D`, paragraph `#56677A`, caption `#7A8792` | Nothing; it is the floor |
| Sage stone (soft surface) | `#A7B8B3` | Small contained blocks inside a section only: rounded stats box, tags, quote box, filter bar, info card, selected rows | Headline `#1F2D3D`, paragraph `#1F2D3D` | ANY section background or edge-to-edge band (primary rule); the hero; buttons |
| Slate blue (secondary) | `#3A5A7A` | Every highlight section: any section meant to stand out, such as a call to action, offer or announcement banner, featured block or sign-up band. Also secondary buttons | Cream `#F6F1E8` | Ordinary content sections; sidebars |
| Headline slate | `#1F2D3D` | Footer only, and dashboard sidebar if a dark sidebar is needed | Cream `#F6F1E8`, caption `#7A8792` | Content sections |

**Primary rule: sage stone is never a section background.** Every ordinary content section sits on cream. **Every highlight section sits on slate blue `#3A5A7A`** with cream text. Headline slate is the footer. There is no light green tint and no other section colour.

Primary green `#5E8C31` is a button, badge and icon colour, not a section background. Mustard `#E0B23A` is never a background larger than a badge. Teak `#8A5A3B` is never a background at all.

## Rule 5: Role discipline

- Buttons: primary green with cream text. Secondary buttons: slate blue with cream text. Mustard is never a button colour.
- Teak brown is for the logo and icons only. Never use it for lines, dividers, borders, text or backgrounds. Separate sections with spacing, never with lines or colour bands.
- Every text and background pair must stay readable. Dark text on cream and sage, cream text on green, slate blue and headline slate.

## Rule 6: Before you finish

Search the code you changed for `#fff`, `#000`, `white`, `black`, `rgb(`, `rgba(`, `opacity` and any hex not in the tables above. Replace every hit with an approved palette colour. If a design truly needs a colour that is not here, stop and ask; do not invent one.

## Design tokens (copy these)

```css
:root {
  --primary: #5E8C31;
  --secondary: #3A5A7A;
  --accent: #E0B23A;
  --text: #56677A;
  --surface: #A7B8B3;
  --bg: #F6F1E8;
  --teak: #8A5A3B;
  --headline: #1F2D3D;
  --subheadline: #4A7A26;
  --paragraph: #56677A;
  --caption: #7A8792;
  --link: #3A5A7A;
  --on-dark: #F6F1E8;
}
```
