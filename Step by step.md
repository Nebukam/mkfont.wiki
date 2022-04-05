This page cover the step-by-step process of creating & exporting a font using MKFont.  
It's easy and straightforward!

---

Quick access
- [From scratch](#from-scratch)
- [Individual glyph editing](#individual-glyph-editing)

---

# From scratch

### Pre-requisites
- **MKFont is installed on your system.**  
    *if not, check out the [release page](https://github.com/Nebukam/mkfont/releases) to download & install it.*
- **A bunch of SVGs** you want to make a font out of.  
    *if not, you can find a sample font in SVG form [here](https://github.com/Nebukam/mkfont/tree/main/assets-dev/font-test/svgs).*  
    *Alternatively, you can copy-paste vector data directly from your vector graphic software of choice, provided it writes SVG data into the clipboard. For example, Adobe Illustrator does.*

1. [Open the app](#1---open-mkfont)
1. [Create a new document](#2---create-a-new-mkfont-document)
    1. [Give your font a name](#3---give-your-font-a-name-optional)
1. [Import SVGs](#4---import-svgs)
    1. [Tweak character rendering](#41---tweak-character-rendering)
    1. [Choose Unicode association](#42---choose-unicode-association)
1. [Tweak your font](#5---tweak-your-font-some-more-optional)
1. [Export the font](#6---export-the-font)

## 1 - Open MKFont
Launch the app.

## 2 - Create a new .mkfont document
There's two main options to choose from.  
You can either start a blank .mkfont file using the `New .mkfont` button, or kickstart one directly by importing your SVG files, using the `New .mkfont from SVGs` button.  
For the sake of the example, **start with an empty document**.

![stepbystep_1](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/stepbystep_1.png)

## 3 - Give your font a name *(optional)*
Located in the editor's header is an `Infos` button. Clicking it will show the font information inspector.  
From there you can **change your font identity & metadata**. This information will be written into the exported font.

![stepbystep_infos](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/stepbystep_infos.png)

## 4 - Import SVGs
In order to import your SVGs and assign them to specific characters within the font, click on the `SVGs` button, located in the editor's header.  
You will be prompted with a dialog asking you to select which SVGs you want to import. Navigate to the files you wish to import and click `Open`.

![stepbystep_4](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/stepbystep_4.png)

> Make sure to check out [Preparing assets](https://github.com/Nebukam/mkfont/wiki/Preparing-assets) !

## 4.1 - Tweak character rendering
The first thing you want to do here is **play around with the transform settings** until you find the best fit for your needs.  
Note that **these settings will be applied to all glyph within the list**. You may tweak them individually afterward, if need be.  
For an in-depth explanation of these settings, check out the [Glyph settings](https://github.com/Nebukam/mkfont/wiki/Glyph-settings) page, and how to go about [preparing assets](https://github.com/Nebukam/mkfont/wiki/Preparing-assets).

## 4.2 - Choose Unicode association
The second thing you'll need to do is **choose which asset is associated to which Unicode value**. Long story short, a Unicode value is an 'address' in the form of an hexadecimal value within the font; that tells the font renderer which glyph to draw based on what character is written down. For example, a lowercase 'a' unicode is '0061'. You can look at this [wikipedia article](https://en.wikipedia.org/wiki/List_of_Unicode_characters) for more infos.  

![stepbystep_412](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/stepbystep_412.png)

Now, unless you have a strong naming convention already, it is likely that your characters are named after.. not Unicodes. It's fine for now, but ultimately it will make everything easier if your imported filenames are architectured in a way that will make unicode association automatic & painless.

## 5 - Tweak your font some more *(optional)*
Now that you've imported a bunch of SVGs, you can tweak them individually.  
In order to quickly find what glyphs are currently existing within the font, you can select the `Glyphs` item under the content browser' `Quick access` category.

![stepbystep_5](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/stepbystep_5.png)

## 6 - Export the font!
There's really not much left to do by that point. Click the `Export` button located on the top left of the editor's header, and that's it!  
Your font is ready.

![stepbystep_6](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/stepbystep_6.png)

# Individual glyph editing

Batch import is nice, but you will most likely need to edit your glyph individually to nit-pick character spacing and all that.  
You have multiple options when it comes to modifying individual glyphs.  
First, find the glyph you want to edit, if it exists, or to add to your font if it isn't part of it already.  
## If it does not exists already : 

![glypheader_empty](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/glypheader_empty.png)

You can:  
1. Add it the font from importing a file
2. Add it to the font from importing the clipboard content
3. Create an empty glyph.

## If it does exists:

![glypheader_exists](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/glypheader_exists.png)

You can:
1. Update it by importing a file
2. Update it by importing the clipboard content
3. Empty its content
4. Copy its content to the clipboard
5. Delete it from the font entirely
