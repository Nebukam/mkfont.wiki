Glyph settings are the parameters that will define how the glyph will be "fitted" within the font coordinates space.  
It works on a non-destructive way so don't get afraid to experiment with different settings until you find the most suitable for your needs & workflow.  
*Options are resolved roughly in their display order.*  

# Main fitting methods
The main fitting methods are a pair of setting that affect how every other parameter will react.

![Inspector metrics](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/inspector_glyph_main.png)

## Boundaries
Define which boundaries are to be used for fitting the glyph within.

| Icon | Title | Description |
|---|---|---|
| ![][bounds_glyph] | **Imported bounds** | Will use the imported bounds if they exist. Will be either the marked bounding box or the SVG viewBox, and fall back to the glyph anchors bounding box |
| ![][bounds_import] | **Mixed bounds** | Will use the vertical dimensions of the imported bounds combined with the horizontal dimensions of the glyph bounding box. This is the default settings as it gives the most flexibility when used along `push` & `shift` values |
| ![][bounds_mixed] | **Glyph bounds** | Will use the bounding box of the glyph. Most suitable when working with icon fonts  |

## Scaling
There is a variety of scaling options. They give better results when the glyphs have been properly prepared beforehand and may sometime produce unexpected results.  
The scale ratio is calculated on the vertical axis only, using the value selected above.

| Icon | Title | Description |
|---|---|---|
| ![][scale_asc] | **Baseline to Ascender** | TBD |
| ![][scale_spread] | **Ascender to Descender** | TBD |
| ![][scale_x] | **Baseline to X-Height** | TBD |
| ![][scale_cap] | **Baseline to CAP-Height** | TBD |
| ![][scale_height] | **Height** | TBD |
| ![][scale_em] | **EM** | TBD |
| ![][scale_manual] | **Manual** | TBD |
| ![][scale_none] | **None** | TBD |

# Alignment & anchoring
Define how the glyph is aligned within the font coordinates system, *after* it has been scaled.
For each axis, the glyph is first aligned toward a selected 'line', then re-anchored in its local space.  

![Inspector metrics](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/inspector_glyph_align.png)

## Vertical align

| Icon | Title | Description |
|---|---|---|
| ![][valign_asc] | **Ascender** | TBD |
| ![][valign_bsl] | **Baseline** | TBD |
| ![][valign_dsc] | **Descender** | TBD |
| ![][valign_center] | **Center** | TBD |

## Vertical anchoring

| Icon | Title | Description |
|---|---|---|
| ![][vanchor_bottom] | **Bottom** | TBD |
| ![][vanchor_center] | **Center** | TBD |
| ![][vanchor_top] | **Top** | TBD |

## Horizontal align

| Icon | Title | Description |
|---|---|---|
| ![][halign_left] | **Bounds min x** | TBD |
| ![][halign_right] | **Bounds max x** | TBD |
| ![][halign_center] | **Center** | TBD |

## Horizontal anchoring

| Icon | Title | Description |
|---|---|---|
| ![][hanchor_left] | **Left** | TBD |
| ![][hanchor_center] | **Center** | TBD |
| ![][hanchor_right] | **Right** | TBD |

# Metrics tweaks

![Inspector metrics](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/inspector_glyph_metrics.png)

## Shift

## Push

## Width

## Height

# Export settings

## Export
Whether or not to include this glyph in the final font

![Inspector metrics](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/inspector_glyph_export.png)




[bounds_glyph]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/bounds_glyph.png
[bounds_import]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/bounds_import.png
[bounds_mixed]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/bounds_mixed.png

[scale_asc]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/scale_asc.png
[scale_spread]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/scale_spread.png
[scale_x]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/scale_x.png
[scale_cap]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/scale_cap.png
[scale_height]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/scale_height.png
[scale_em]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/scale_em.png
[scale_manual]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/scale_manual.png
[scale_none]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/scale_none.png

[valign_asc]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/valign_asc.png
[valign_bsl]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/valign_bsl.png
[valign_dsc]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/valign_dsc.png
[valign_center]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/valign_center.png
[vanchor_bottom]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/vanchor_bottom.png
[vanchor_center]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/vanchor_center.png
[vanchor_top]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/vanchor_top.png

[halign_left]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/halign_left.png
[halign_right]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/halign_right.png
[halign_center]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/halign_center.png
[hanchor_left]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/hanchor_left.png
[hanchor_center]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/hanchor_center.png
[hanchor_right]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/hanchor_right.png

