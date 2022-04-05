MKFont is designed to work with (at least somewhat) prepared assets.  

That doesn't mean they have to be prepared *for* MKFont, but having a strong, consistent workflow in your glyph creation process will make your life easier (in and out of MKFont).  
The flexibility & non-destructiveness of MKFont relies on a single, critical assumption: **the bottom edge of the SVG viewBox (if it exists) represents the baseline of the (font) glyph, while the top edge is the ascent of the font.**.  
This doesn't have to be true, but most of the scale & fit options rely on some consistent logic along the line of the one described above.

### Checklist :
- [Flattened shapes](#flattened-shapes)
- [Glyph baseline & boundaries](#glyph-baseline--boundaries)
- [Artboard & filename for batch export](#artboard--file-names)

<br>

---

# Flattened shapes

When exporting your SVGs, make sure you don't export strokes but **shapes**.  

![no_bounds_modes](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/path_stroke.png)

Strokes won't render in the font. *However they will still be imported, to support some really specific use cases where the font is intended to be used inside other software as raw path data (such as a 3D applications); hence you need to be careful when importing content.*

> Note that depending on what kind of stroke you use, Illustrator flattens some of it at export without you having to expand the objects. Hence, if you're using something other than the default strokes, give it a try as-is, you might get lucky.

<br>

---

# Glyph baseline & boundaries
Most of the math in MKFont assume that **the baseline of a glyph can be extracted from the imported SVG data**.  
If you intend to make an icon font with centered glyphs, ignore this page and jump to [Icon fonts](Icon fonts).

There are two ways MKFont looks for baseline data:
- Custom "marked" bounds
- If it does not exist, it will use the SVG existing boundaries (viewBox).
- if all fails, fallback to width and heigh *(this is not desirable)*

## Marked bounds
The code isolate **all content within the imported SVG that has a specific color**, and calculate their bounding box.  
If it exists, it will be stripped from the SVG and used as the main bounding box.  
> By default, this color is **Magenta**, a.k.a #FF00FF, a.k.a #F0F.  
> *For now it's only customizable during list import, and is expected to be #FF00FF otherwise.*

The processor should be clever enough to find these "marked paths" (no matter how they have be exported). *If not, please fill a bug [here](https://github.com/Nebukam/mkfont/issues) (I will need that pesky SVG!)*

![illustrator_mark_preview](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/illustrator_mark_preview.png)
> *Side note* : Illustrator does not export a viewBox when copy-pasting data to the clipboard. Instead, it is set to the boundary of the selection, which is useless; hence the need for a simple way to define bounds.

### Relationship with Glyph boundaries
The boundaries used by MKFont math is highlighted in green for each bound mode respectively :  

![marked_bounds_modes](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/marked_bounds_modes.png)

### How it will align (to ascender)
*(Note that scaling to ascender is for demonstration purposes, there are other options available)*  

![marked_align_modes](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/marked_align_modes.png)

## ViewBox bounds
If no marked bound is found, MKFont will use the SVG viewBox.  
Depending on how (and from where) the SVG is exported, it will have a `viewBox` property.  
For example, if you are using Adobe Illustrator, when exporting artboard as individual files, the artboard itself will act as a viewBox :

![illustrator_artboard_preview](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/illustrator_artboard_preview.png)

### Relattionship with Glyph boundaries
*(Note that scaling to ascender is for demonstration purposes, there are other options available)*  

![viewbox_bounds_modes](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/viewbox_bounds_modes.png)

### How it will align (to ascender)

![viewbox_align_modes](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/viewbox_align_modes.png)

## Width & Height
If no viewBox is found, the bounds will be set to the glyph' width and height, which is rather bad because there's no reliable way to extract a baseline from that.  
Unless you work on an icon font, in which case glyphs are centered within static, family-defined bounds, that's not going to do the job :

![no_bounds_modes](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/no_bounds_modes.png)

Scaling will look rather the same no matter the selected option.


<br>

---

# Artboard & file names

When working with Adobe Illustrator, the most efficient way is to have one artboard per glyph.  
Having a strong name convention for these artboards is key when using the `export as` > `SVG` and `use artboard` checked.  

![artboard_checkbox](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/artboard_checkbox.png)

This will export each artboard to individual files using the following pattern : {filename}_{artboard-name}.svg.  
There are some caveats tho : **Illustrator all-caps artboards names at export**, and add a numeric increment if artboards have the same name.  

In order to work around these caveats, MKFont batch import look for unicode hexadecimal inside the filename (thus, artboard name), formatted as `U+HEX`.    

---

Say you want to export a `lowercase a`, from the `Basic Latin` character set. Its hexadecimal value is `61`.
If selected in MKFont, you'll notice the Unicode hex value is displayed in the glyph inspector :  
![lowercase_a_basiclatin](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/lowercase_a_basiclatin.png)  
You can click the tag in order to paste its value in the clipboard.

In that case, `U+0061` will be pasted into your clipboard, in order to be used as artboard name within illustrator.  

These values can also be found on [Wikipedia's unicode page](https://en.wikipedia.org/wiki/List_of_Unicode_characters).  
<br>  


For more about how batch import works, and how to optimize around it, check the [Batch import]() documentation.