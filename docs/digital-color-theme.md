# Digital product color theme

**Status: working draft.** Evergreen is the selected starting default for
Foundation digital products, not an adopted standard or requirement. Projects
may adapt the colors to their platform and needs.

The previews are illustrative mockups of a Foundation website and a DocFX-style
project documentation site. They are **not** screenshots of actual Astro or
DocFX output; layouts and content are placeholders. Each preview shows both
light and dark appearances.

## Evergreen preview

[Evergreen](theme-previews/evergreen.png) uses natural green, closest to the
mark's green.

The [editable SVG source](../source/theme-previews/evergreen.svg) is available
for updating the preview. To refresh the PNG after editing the SVG, run the
following from the repository root with `rsvg-convert` installed:

```sh
rsvg-convert --output docs/theme-previews/evergreen.png source/theme-previews/evergreen.svg
```

### Evergreen (selected default)

| Role | Light | Dark |
| --- | --- | --- |
| Background | `#F6F9F6` | `#111D18` |
| Surface | `#FFFFFF` | `#1C3026` |
| Text | `#1C2923` | `#F2F9F3` |
| Muted text | `#485B50` | `#B9D0C0` |
| Link | `#075D34` | `#79D6A3` |
| Primary action | `#0B6B3A` | `#8AD5A5` |
| Primary action hover | `#07552F` | `#A8E5BB` |
| Text on primary action | `#FFFFFF` | `#102419` |
| Border | `#64786A` | `#8BA896` |
| Focus | `#075D34` | `#A5E8B8` |
| Decorative accent | `#0EA5A4` | `#F2B705` |

## Shared status colors

These suggested text/background pairs complement the Evergreen theme.
Use a descriptive label or icon as well as color to communicate status.

| Status | Light text | Light background | Dark text | Dark background |
| --- | --- | --- | --- | --- |
| Information | `#18466C` | `#E6F1FA` | `#BEDCFF` | `#1E354D` |
| Success | `#14532D` | `#E2F5E9` | `#B8EFCA` | `#18382A` |
| Warning | `#663C00` | `#FFF1CD` | `#FFE3A3` | `#4A3513` |
| Error | `#8F1D1D` | `#FFE8E6` | `#FFD2D0` | `#4A2628` |

## Applying and checking a theme

- Use **background** for the page or application canvas, and **surface** for
  cards, menus, fields, and similar areas. Use text, muted text, and link colors
  on either of those backgrounds.
- Pair **text on primary action** with both the primary and its hover color.
  For secondary actions, start with a surface background, link-colored text,
  and a visible border. Underline links in body text; do not rely on color
  alone to distinguish links, states, or statuses.
- Use the **border** color for boundaries that must be visible. The **focus**
  color is a starting point for focus indicators: check it against every
  adjacent color, including the control itself. A gap or a two-color
  indicator can help where a single outline is insufficient.
- Decorative accents are not automatically suitable for text, icons, controls,
  or focus indicators. Check the mark on its actual background; a light surface
  behind it can improve visibility in dark layouts.
- Provide clear hover, keyboard focus, selected, and disabled states using
  appropriate labels or visual cues. Honor platform conventions and allow
  visitors to choose a theme or follow their system setting where appropriate.

For these draft values, normal text, muted text, and links were checked against
both background and surface; primary text was checked against primary and hover;
and status text was checked against its paired status background. Each of those
combinations has at least **4.5:1** contrast. Border and focus colors were
checked against background and surface at **3:1** or greater. These checks do
not cover every possible component or state and do not establish conformance.
Test the actual product in both themes, including keyboard, screen-reader,
zoom, and other relevant accessibility checks.

See the proposed [organization-wide accessibility guidance](https://github.com/MavFi-Foundation/mff-docs-public/blob/main/process/accessibility.md)
for the broader evaluation approach.
