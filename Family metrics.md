Family metrics control global parameters inside the font.  

---

Quick access
- [Resolution](#resolution)
- [EM Size](#em-size)
- [Baseline](#baseline)
- [Ascender](#ascender)
- [Descender](#descender)
- [X height](#x-height)
- [CAP height](#cap-height)
- [Height](#height)
- [Width](#width)
- [Shift](#shift)
- [Push](#push)

---

# Metrics
Here is a small breakdown of what is what in the coordinate space. The pink square represents the EM Size boundaries (it does matters vertically, not so much horizontally).

<p align="center" width="100%"><img width="100%" src="https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/metrics.png"></p> 

## Resolution

![Inspector metrics](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/inspector_metrics_res.png)

### **EM Size**
The most important one is `EM Size`, as every other metric is relative to that value.

When the font is rendered at 40pt, glyphs are scaled so that the specified font `EM` fits that 40pt.  
It also affects glyph rendering precision (more on that at the end of this page), **which you should care about**.

>*Every other metric is used solely to place glyph graphics within the EM space in a non-destructive way: they are helpers; apart from the `Ascender` & `EM Size` values, none of them is written in the exported font.*

**EM Resample**  
When enabled, changing the EM Size will rescale every other parameter accordingly. You likely want resampling to be turned on by default.

## Metrics

![Inspector metrics](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/inspector_metrics_met.png)

### **Baseline**
The `Baseline` is the, ... well, baseline position within the font space. It is the metrics from which other metrics such as `Ascender`, `Descender`, `X-Height` & `Cap-height` are calculated.  
It represents an abstract line on which characters are sitting -- but it ultimately depends on your settings & assets.

### **Ascender**
The `Ascender` represents the tallest, non-accented height found within your font. By default, it is equal to the baseline value.  
However, you can scale it up or down to affect the final glyph' size within the EM space. When doing so, you may choose to `resample` the two related values: `X` & `Cap` height. Resampling basically means that related metrics will be scaled along the way to preserve the current aspect of the font.

**Ascender Resample**  
When enabled, changing the Ascender value will rescale the X-Height & Cap-height parameter accordingly.

### **Descender**
The `Descender` is the opposite of `Ascender` and represent the lowest point in the whole font. 

## Control metrics
Control metrics values are exposed to give global control over glyphs that are scaled along with them.

![Inspector metrics](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/inspector_metrics_con.png)

### **X height**
The `X height` represents the height of the lowercase `x` within your font. 

### **CAP height**
The `CAP height` represents the height of the uppercase letter within your font.

### **Height**
The `height` is an arbitrary value that is used to scale glyphs that are using `height` as size reference.

### **Width**
The `width` represents the default width of a glyph within the font.  
Unlike other metrics, this one can affect a lot of things at the same time, as multiple glyph parameters rely on it, i.e `horizontal align` & `horizontal anchoring`, as well as being the reference value when `Monospace` is set to true.

### **Monospace**
When enabled, every glyph width is overwritten by the `width` value (don't worry, you won't loose individual values), effectively making every glyph the same width.

## Glyph boundaries

![Inspector metrics](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/inspector_metrics_bou.png)

### **Shift**
Default `shift` value for the glyphs that don't have an individual value set.

### **Push**
Default `push` value for the glyphs that don't have an individual value set.

---
## EM Size & Floating-point precision
In order to keep as much fidelity as possible, you shouldn't go much lower than 1000 EM Size (you cannot go lower than 20).  
The MKFront viewport will render the font at perfect fidelity, which is misleading when it comes to the exported font.  
Here are some examples of exported font rendering with different EM Size:
<p align="center" width="100%"><img width="100%" src="https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/preview_em.png"></p>  

As you can see, the lower you go, the more dramatically lacking the precision becomes -- **with no benefit** whatsoever.
