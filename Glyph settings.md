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
| x | **Imported bounds** | Will use the imported bounds if they exist. Will be either the marked bounding box or the SVG viewBox, and fall back to the glyph anchors bounding box |
| x | **Mixed bounds** | Will use the vertical dimensions of the imported bounds combined with the horizontal dimensions of the glyph bounding box. This is the default settings as it gives the most flexibility when used along `push` & `shift` values |
| x | **Glyph bounds** | Will use the bounding box of the glyph. Most suitable when working with icon fonts  |

## Scaling
There is a variety of scaling options. They give better results when the glyphs have been properly prepared beforehand and may sometime produce unexpected results.  
The scale ratio is calculated on the vertical axis only, using the value selected above.

| Icon | Title | Description |
|---|---|---|
| x | **Baseline to Ascender** | TBD |
| x | **Ascender to Descender** | TBD |
| x | **Baseline to X-Height** | TBD |
| x | **Baseline to CAP-Height** | TBD |
| x | **Height** | TBD |
| x | **EM** | TBD |
| x | **Manual** | TBD |
| x | **None** | TBD |

# Alignment & anchoring
Define how the glyph is aligned within the font coordinates system, *after* it has been scaled.
For each axis, the glyph is first aligned toward a selected 'line', then re-anchored in its local space.  

![Inspector metrics](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/inspector_glyph_align.png)

## Vertical align

| Icon | Title | Description |
|---|---|---|
| x | **Ascender** | TBD |
| x | **Baseline** | TBD |
| x | **Descender** | TBD |
| x | **Center** | TBD |

## Vertical anchoring

| Icon | Title | Description |
|---|---|---|
| x | **Bottom** | TBD |
| x | **Center** | TBD |
| x | **Top** | TBD |

## Horizontal align

| Icon | Title | Description |
|---|---|---|
| x | **Bounds min x** | TBD |
| x | **Bounds max x** | TBD |
| x | **Center** | TBD |

## Horizontal anchoring

| Icon | Title | Description |
|---|---|---|
| x | **Left** | TBD |
| x | **Center** | TBD |
| x | **Right** | TBD |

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
