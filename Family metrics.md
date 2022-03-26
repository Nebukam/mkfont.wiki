Family metrics control global parameters inside the font.  
The most important one is `EM units`, as every other metric is relative to that value.

When the font is rendered at 40pt, glyphs are scaled so that the specified font `EM` fits that 40pt.  
It also affects glyph rendering precision (more on that here)


## EM Units & Floating point precision
In order to keep as much fidelity as possible, you shouldn't go much lower than 1000 EM Units (you cannot go lower than 20).  
The MKFront viewport will render the font at perfect fidelity, which is misleading when it comes to the exported font.  
Here are some examples of exported font rendering with different EM Units :
<p align="center" width="100%"><img width="100%" src="https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/preview_em_1000.png"></p>
<p align="center" width="100%"><img width="100%" src="https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/preview_em_100.png"></p>
<p align="center" width="100%"><img width="100%" src="https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/preview_em_50.png"></p>
<p align="center" width="100%"><img width="100%" src="https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/preview_em_20.png"></p> 
As you can see, the lower you go, the more dramaticly lacking the precision becomes.