## What is MKFont ?
Long story short, **MKFont is an app that takes a bunch of vector graphics files (SVGs) and make a font out of them**.  
Once imported, you have tight controls over font metrics, how glyphs are placed, scaled, etc.  
MKFont however, is **not a glyph editor**, in the sense that you cannot create vector graphics inside the app. It only works with imported files.

---

Quick access
 - [Quick start](https://github.com/Nebukam/mkfont/wiki/Step-by-step)
 - [Preparing assets](https://github.com/Nebukam/mkfont/wiki/Preparing-assets)
 - [Batch import](https://github.com/Nebukam/mkfont/wiki/Batch-import)
 - Settings : [Family](https://github.com/Nebukam/mkfont/wiki/Family-settings) | [Glyph](https://github.com/Nebukam/mkfont/wiki/Glyph-settings)
 - [Tips](https://github.com/Nebukam/mkfont/wiki/Tips)

---

## Why?
Designing fonts is hard -- most glyph editors require in-depth knowledge of typography and often have rather intimidating and intricate toolsets.  
There are incredible font editors out there, but they don't integrate well with my (gamedev) tools & worflows. Instead, I'm used to & comfortable with more general vector graphics software, such as Adobe Illustrator, but it's not a font editor.  
**MKFont aims to bridge that gap**. It's very niche, has oddly specific use cases, and is an heresy to academic type designers. But if you're still reading this, you might have found a new companion!


## Overview

> Most items in the app have handy informational tooltips if you hover them long enough ;)

A brief overview of the UI:

### Landing Page

![screenshot_landing](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/screenshot_landing.png)

- **From here, you can create a new file :**
    - `New .mkfont`   
    *Create a new empty .mkfont file in memory. It won't exist on disk until you save it at least once.*
    - `New .mkfont from TTF`  
    *Create a new .mkfont file in memory by importing glyphs & metrics from a selected .ttf file on disk.*
    - `New .mkfont from SVGs`  
    *Create a new .mkfont file in memory by importing glyphs from a selection of any number of .svg files on disk.*

### Font Editor

The font editor is made out of multiple inspectors & viewports. Its primary objective is to allow you to **browse through the entirety of Unicode characters and choose which one you want to be included in your font**. Because there is a metric ton of them, there's a bit of help to sort through them.

![screenshot_editor_nums](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/screenshot_editor_nums.png)

1. Content inspector  
2. Glyph Browser  
3. Notable Inspectors  
4. Glyph inspector  

  
#### **1 - Content inspector**
The content browser is straightforward to use. Selecting an item in there will update the active glyph selection displayed in the editor's viewport.  
There are three main categories of content:
- **Family content**
    - `Glyphs` : all the glyphs that currently exist in your font.
    - `Ligatures` : all the ligatures that currently exist in your font.
    - `Components` : all the components that currently exist in your font (not implement in beta)
    - `All` : all the "known & named" unicode glyph.  
    *This last item exist for the purpose of making global search easier.*
- **Categories**
    - `Categories` are glyph groups as per Unicode specifications.  
    *Not all unicode glyphs are categorized, only around 34000 are.*
- **Unicode blocks**
    - All known `Unicode blocks`.  
    *Note that these aren't languages but character sets, often used by multiple languages.*

#### **2 - Glyph Browser**
The browser is showing a selection of glyph according to the item last selected within the content inspector.  
There's nothing special about it, expect maybe that it has a search feature you can toggle on & off.  

#### **3 - Notable Inspectors**
In the editor header you'll notice a bunch of inspector prompts. The most important one being :
- **Family infos**  
    Change & set family infos such as its `name`, `style`, `copyright`, `metadata` etc.
- **Family metrics**  
    This inspector is crucial to tweaking your font.  
    It allows you to change the global font `metrics` and affect how your font will render in the end. Each parameter is covered in depth in its [own section](https://github.com/Nebukam/mkfont/wiki/Family-metrics).

#### **4 - Glyph Editor**
The glyph editor is where you can do in-depth tweak to a single glyph.  


> **Side note on control glyphs** : Control glyphs unicodes are locked out from editing by design. They have very little value as glyph, and create lots of noise. They will be made accessible in future versions using an opt-in option; but for now they're simply ignored. As a result, Basic Latin & supplements are truncated from 0000..007F to 0020..007F and 0080..00FF to 00A0..00FF, respectively.
