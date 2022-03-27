Family metrics control global parameters inside the font.  

# Metrics
Here's a small breakdown of what name means what. The pink square represents the EM units boundaries (it does matters vertically, not so much horizontally).


### 1 - EM Units  
The most important one is `EM units`, as every other metric is relative to that value.

When the font is rendered at 40pt, glyphs are scaled so that the specified font `EM` fits that 40pt.  
It also affects glyph rendering precision (more on that at the end of this page), **which you should definitely care about**.

> *Every other metric is used solely to place glyph graphics within the EM space in a non-destructive way : they are helpers; apart from the `Ascender` & `EM units` values, none of them is written in the exported font.*

### 2 - Baseline
The `Baseline` is the, ... well, baseline position within the font space. It is the metrics from which other metrics such as `Ascender`, `Descender`, `X-Height` & `Cap-height` are calculated.  
It represent an abstract line on which characters are sitting -- but it ultimately depends on your settings & assets.

### 3 - Ascender
The `Ascender` represents the tallest, non-accented height found within your font. By default, it is equal to the baseline value.  
However, you can scale it up or down in order to affect the final glyph' size within the EM space. When doing so, you may choose to `resample` the two related values : `X` & `Cap` height. Resampling basically means that related metrics will be scaled along the way to preserve the current aspect of the font.

### 4 - Descender
The `Descender` is the opposite of `Ascender`, and represent the lowest point in the whole font. 

---
## EM Units & Floating point precision
In order to keep as much fidelity as possible, you shouldn't go much lower than 1000 EM Units (you cannot go lower than 20).  
The MKFront viewport will render the font at perfect fidelity, which is misleading when it comes to the exported font.  
Here are some examples of exported font rendering with different EM Units :
<p align="center" width="100%"><img width="100%" src="https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/preview_em_1000.png"></p>
<p align="center" width="100%"><img width="100%" src="https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/preview_em_100.png"></p>
<p align="center" width="100%"><img width="100%" src="https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/preview_em_50.png"></p>
<p align="center" width="100%"><img width="100%" src="https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/preview_em_20.png"></p>  

As you can see, the lower you go, the more dramaticly lacking the precision becomes -- **with no benefit** whatsoever.