# Brand assets and website use

**Status: working draft.** This is practical guidance for the current assets,
not an approved brand policy or permission to publish them. Confirm ownership,
usage rights, and publication approval before distributing assets.
See the [asset provenance and proposed use record](asset-rights.md).

## Choosing an asset

| Use | Starting point | Notes |
| --- | --- | --- |
| Website mark | [SVG mark](../publish/marks/mavfi-mark.svg) | Self-contained SVG, but its mark is an embedded 512 × 512 raster image, not scalable vector artwork. |
| Browser tab | [Favicon](../publish/icons/mavfi-favicon.ico) | Contains 16 × 16 and 32 × 32 versions. Check legibility at actual size. |
| Apple touch icon | [Touch icon](../publish/icons/mavfi-apple-touch-icon-180x180.png) | A 180 × 180 PNG with a white background. |
| Wide banner | [Light and dark banners](../publish/banners/) | Names describe the background color included in each banner. |
| Link preview | [Social card](../publish/social/mavfi-social-card-1200x630.png) | A draft 1200 × 630 PNG for a general Foundation page. Review it before use. |

The [source mark](../source/marks/mavfi-mark.png) is a 512 × 512 PNG. The
experimental [vector trace](../source/marks/mavfi-mark-vector-draft.svg) uses
scalable paths, but approximates the original artwork and has not replaced the
existing mark. Review it before considering it for distribution.

The social card's [editable SVG source](../source/mavfi-social-card.svg) embeds a
copy of that PNG so it can be previewed independently. If the source mark
changes, update the embedded copy before exporting the card. The exported
social card is a standalone PNG. With `rsvg-convert` installed, render it from
the repository root with:

```sh
rsvg-convert --output publish/social/mavfi-social-card-1200x630.png source/mavfi-social-card.svg
```

The SVG uses locally available fonts, so its text may render differently on
another system.

## Presenting the mark

- Preserve the artwork's proportions, and provide enough surrounding space to
  distinguish it from nearby content.
- Check the mark against the actual background, especially at small sizes.
  Avoid enlarging the raster artwork beyond where it appears clear.
- Use meaningful alternative text when an image conveys information, such as
  `MavFi Foundation` for a logo linking to the home page. If adjacent text
  already supplies the same information, an empty alternative may be more
  appropriate. A linked image still needs an accessible link name.
- Treat the current colors and typography as existing design choices, not a
  complete or approved design system. The banner SVGs use font fallbacks, so
  their text may render differently on systems without the preferred font.

## Proposed digital product visual foundation

These are starting points for websites, documentation, and applications, not
an adopted brand standard. Consider light and dark themes where appropriate,
and test the actual components in each. Native applications should also
consider their platform's accessibility and theming guidance.

| Color | Value | Suggested use |
| --- | --- | --- |
| Charcoal | `#1C2428` | Dark backgrounds |
| Green | `#0B6B3A` | Links and primary actions, where contrast is sufficient |
| Teal | `#0EA5A4` | Accents |
| Gold | `#F2B705` | Highlights and decorative details |

The green, teal, and gold values are sampled from the current raster mark.
Green on white has a contrast ratio of approximately 6.61:1. Teal on white
is approximately 3.03:1, and gold on white is approximately 1.82:1; avoid
those combinations for ordinary text. Evaluate text, controls, focus states,
and other meaningful elements against their actual backgrounds.

For typography, start with system sans-serif fonts for headings and body text,
and system monospace fonts for code. This avoids an additional font dependency
while the visual design is being developed.

Evergreen is the selected starting default for light and dark color roles;
projects may adapt it. See the [digital product color theme](digital-color-theme.md)
for its values and preview.

## Website integration

The website should serve its selected icon files and reference them from its
HTML. For social previews, use an absolute public URL for the selected image
in the page's Open Graph metadata once the site and image are published.
Different pages may need their own titles, descriptions, and preview images.
Social platforms can crop or cache previews, so inspect the result after
publishing.

The proposed [accessibility guidance](https://github.com/MavFi-Foundation/mff-docs-public/blob/main/process/accessibility.md)
recommends evaluating the complete published experience. These assets alone
do not establish accessibility or conformance.
