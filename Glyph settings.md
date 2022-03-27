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
| ![][1] | **Imported bounds** | Will use the imported bounds if they exist. Will be either the marked bounding box or the SVG viewBox, and fall back to the glyph anchors bounding box |
| ![][2] | **Mixed bounds** | Will use the vertical dimensions of the imported bounds combined with the horizontal dimensions of the glyph bounding box. This is the default settings as it gives the most flexibility when used along `push` & `shift` values |
| ![][3] | **Glyph bounds** | Will use the bounding box of the glyph. Most suitable when working with icon fonts  |

## Scaling
There is a variety of scaling options. They give better results when the glyphs have been properly prepared beforehand and may sometime produce unexpected results.  
The scale ratio is calculated on the vertical axis only, using the value selected above.

| Icon | Title | Description |
|---|---|---|
| ![][4] | **Baseline to Ascender** | TBD |
| ![][5] | **Ascender to Descender** | TBD |
| ![][6] | **Baseline to X-Height** | TBD |
| ![][7] | **Baseline to CAP-Height** | TBD |
| ![][8] | **Height** | TBD |
| ![][9] | **EM** | TBD |
| ![][10] | **Manual** | TBD |
| ![][11] | **None** | TBD |

# Alignment & anchoring
Define how the glyph is aligned within the font coordinates system, *after* it has been scaled.
For each axis, the glyph is first aligned toward a selected 'line', then re-anchored in its local space.  

![Inspector metrics](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/inspector_glyph_align.png)

## Vertical align

| Icon | Title | Description |
|---|---|---|
| ![][12] | **Ascender** | TBD |
| ![][13] | **Baseline** | TBD |
| ![][14] | **Descender** | TBD |
| ![][15] | **Center** | TBD |

## Vertical anchoring

| Icon | Title | Description |
|---|---|---|
| ![][16] | **Bottom** | TBD |
| ![][17] | **Center** | TBD |
| ![][18] | **Top** | TBD |

## Horizontal align

| Icon | Title | Description |
|---|---|---|
| ![][19] | **Bounds min x** | TBD |
| ![][20] | **Bounds max x** | TBD |
| ![][21] | **Center** | TBD |

## Horizontal anchoring

| Icon | Title | Description |
|---|---|---|
| ![][22] | **Left** | TBD |
| ![][23] | **Center** | TBD |
| ![][24] | **Right** | TBD |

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




[1]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/bounds_glyph.png
[2]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/bounds_import.png
[3]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/bounds_mixed.png

[4]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/scale_asc.png
[5]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/scale_spread.png
[6]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/scale_x.png
[7]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/scale_cap.png
[8]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/scale_height.png
[9]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/scale_em.png
[10]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/scale_manual.png
[11]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/scale_none.png

[12]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/valign_asc.png
[13]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/valign_bsl.png
[14]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/valign_dsc.png
[15]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/valign_center.png
[16]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/vanchor_bottom.png
[17]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/vanchor_center.png
[18]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/vanchor_top.png

[19]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/halign_left.png
[20]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/halign_right.png
[21]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/halign_center.png
[22]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/hanchor_left.png
[23]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/hanchor_center.png
[24]: https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/icons/hanchor_right.png

