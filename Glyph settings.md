Glyph settings are the parameters that will define how the glyph will be "fitted" within the font coordinates space.  
It works on a non-destructive way so don't get afraid to experiment with different settings until you find the most suitable for your needs & workflow.  
*Options are resolved roughly in their display order.*  

---

Quick access
- [Boundaries](#boundaries)
- [Scaling](#scaling)
- [Vertical align & anchoring](#vertical-align)
- [Horizontal align & anchoring](#horizontal-align)
- [Metric tweaks](#metrics-tweaks)

---

# Fitting rules
The main fitting rules are a pair of setting that affect how every other parameter will be calculated.

![Inspector metrics](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/inspector_glyph_main.png)

## Boundaries
Define which boundaries are to be used for fitting the glyph within.

| Icon | Name | Outcome |
|---|---|---|
| ![][bounds_glyph] | **Imported bounds** | Will use the imported bounds if they exist. Will be either the marked bounding box or the SVG viewBox, and fall back to the glyph anchors bounding box |
| ![][bounds_import] | **Mixed bounds** | Will use the vertical dimensions of the imported bounds combined with the horizontal dimensions of the glyph bounding box. This is the default settings as it gives the most flexibility when used along `push` & `shift` values |
| ![][bounds_mixed] | **Glyph bounds** | Will use the bounding box of the glyph. Most suitable when working with icon fonts  |

## Scaling
There is a variety of scaling options. They give better results when the glyphs have been properly prepared beforehand and may sometime produce unexpected results.  
The scale ratio is calculated on the vertical axis only, using the value selected above (`Boundaries`) against the value selected below (`Scaling`).

| Icon | Name | Outcome |
|---|---|---|
| ![][scale_asc] | **Baseline to Ascender** | Uses the distance between the font `Baseline` & `Ascender`. |
| ![][scale_spread] | **Ascender to Descender** | Uses the distance between the font `Ascender` and `Descender`. Since the `Descender` is usually a negative value, its value is substracted to the `Ascender`. |
| ![][scale_x] | **Baseline to X-Height** | Users the `X-Height` value. |
| ![][scale_cap] | **Baseline to CAP-Height** | Uses the `CAP-height` value. |
| ![][scale_height] | **Height** | Uses the `height` value from the font global metrics. |
| ![][scale_em] | **EM** | Uses the `EM Size` value from the font global metrics. |
| ![][scale_manual] | **Manual** | Uses a user-specified value for scaling. This is especially useful with icon fonts. |
| ![][scale_none] | **None** | Uses the imported vector as-is, with no scaling applied. This isn't super useful but gives you the ability to better gauge the relationship between your working SVG scale, and how it is then scaled inside MKFont. |

# Alignment & anchoring
Define how the glyph is aligned within the font coordinates system, *after* it has been scaled.
For each axis, the glyph is first aligned toward a selected 'line', then re-anchored in its local space.  

![Inspector metrics](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/inspector_glyph_align.png)

### Vertical
## Vertical align

| Icon | Name | Outcome |
|---|---|---|
| ![][valign_asc] | **Ascender** | Alignement will be based on the `Ascender`, and then offset according to `vertical anchoring` value. |
| ![][valign_bsl] | **Baseline** | Alignement will be based on the `Baseline`, and then offset according to `vertical anchoring` value. |
| ![][valign_dsc] | **Descender** | Alignement will be based on the `Descender`, and then offset according to `vertical anchoring` value. |
| ![][valign_center] | **Center** | Alignement will be based on the `Height` value from the font global metrics, and then offset according to `vertical anchoring` value. |

## Vertical anchoring

| Icon | Name | Outcome |
|---|---|---|
| ![][vanchor_bottom] | **Bottom** | Aligns the bottom of the selected boundary type so it fits with the selected `vertical align` 'line' |
| ![][vanchor_center] | **Center** | Aligns the center of the selected boundary type so it fits with the selected `vertical align` 'line' |
| ![][vanchor_top] | **Top** | Aligns the top of the selected boundary type so it fits with the selected `vertical align` 'line' |

### Horizontal
## Horizontal align

| Icon | Name | Outcome |
|---|---|---|
| ![][halign_left] | **Bounds min x** | Alignement will be based on the `left` (x=0), and then offset according to `horizontal anchoring` value. |
| ![][halign_right] | **Bounds max x** | Alignement will be based on the `width` from the font global metrics (or the glyph's if overriden), and then offset according to `horizontal anchoring` value. |
| ![][halign_center] | **Center** | Alignement will be based on the `width` from the font global metrics, and then offset according to `horizontal anchoring` value. |

## Horizontal anchoring

| Icon | Name | Outcome |
|---|---|---|
| ![][hanchor_left] | **Left** | Aligns the left of the selected boundary type so it fits with the selected `horizontal align` 'line' |
| ![][hanchor_center] | **Center** | Aligns the center of the selected boundary type so it fits with the selected `horizontal align` 'line' |
| ![][hanchor_right] | **Right** | Aligns the right of the selected boundary type so it fits with the selected `horizontal align` 'line' |

# Metrics tweaks

![Inspector metrics](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/inspector_glyph_metrics.png)

## Shift
> Only available when `Horizontal align` is set to `left`.  

Pushes the glyph to the right by the specified value, in font coordinate space.  
**Using values between -1..1 will consider the value to be relative to the glyph size**, instead of an absolute offset. *i.e, 0.1 will be equalt to 10% of the glyph' width.*

## Push
> Only available when `Horizontal align` is set to `left`.  

Expands the width of the glyph by the specified value, from the glyph bounding box' `right` side.  
**Using values between -1..1 will consider the value to be relative to the glyph size**, instead of an absolute offset. *i.e, 0.1 will be equalt to 10% of the glyph' width.*

## Width
Define the width of the glyph, to be used by other rules such as `horizontal align` & `horizontal anchoring`.  
If not overriden, uses the value from the font metrics.

## Height
Define the height of the glyph, to be used by other rules such as `vertical align` & `vertical anchoring`.  
If not overriden, uses the value from the font metrics.

# Export settings

## Export
Whether or not to include this glyph in the final font. Non-exported glyphs are **not** removed from the mkfont file.

![Inspector metrics](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/inspector_glyph_export.png)


[bounds_glyph]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/bounds_glyph.png
[bounds_import]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/bounds_import.png
[bounds_mixed]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/bounds_mixed.png

[scale_asc]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/scale_asc.png
[scale_spread]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/scale_spread.png
[scale_x]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/scale_x.png
[scale_cap]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/scale_cap.png
[scale_height]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/scale_height.png
[scale_em]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/scale_em.png
[scale_manual]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/scale_manual.png
[scale_none]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/scale_none.png

[valign_asc]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/valign_asc.png
[valign_bsl]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/valign_bsl.png
[valign_dsc]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/valign_dsc.png
[valign_center]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/valign_center.png
[vanchor_bottom]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/vanchor_bottom.png
[vanchor_center]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/vanchor_center.png
[vanchor_top]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/vanchor_top.png

[halign_left]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/halign_left.png
[halign_right]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/halign_right.png
[halign_center]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/halign_center.png
[hanchor_left]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/hanchor_left.png
[hanchor_center]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/hanchor_center.png
[hanchor_right]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/icons/hanchor_right.png

