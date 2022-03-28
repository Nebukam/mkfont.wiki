Here are some tips & infos to help speed up your workflow when using MKFont.

---

Quick access
 - [Quick start](https://github.com/Nebukam/mkfont/wiki/Step-by-step)

---

## Search
Have a look at the [Search tool](https://github.com/Nebukam/mkfont/wiki/Search-tool) page, it contains some super helpful infos, and it does make life easier depending on the type of content you work with.

## Bookmarking glyphs for later

![copypaste](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/bookmark.png)

While there is no "bookmark" function just yet for you to quickly retrieve glyphs & specific unicodes, you can create an empty glyph using the "empty data" button.  
This will make it easy to retrieve later on as it is now considered "part of your font" (even tho it will be an empty glyph).  

> That same option is also useful to create empty glyph & spaces with tightly controlled width.


## Copying glyphs

![copypaste](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/copypaste.png)

When using the `Copy to clipboard` action on top of the glyph inspector, it writes an SVG object into the clipboard.  
That SVG also contains some metadata specific to MKFont, meaning :
- You can do a ctrl+v inside Illustrator to retrieve the vector data stored inside the .mkfont
- You can use the `Import from clipboard` action, also located on top of the glyph inspector to copy/paste glyphs withing the app

## Exporting a list of unicodes

![uniexport](https://raw.githubusercontent.com/Nebukam/mkfont/main/assets/docs/uniexport.png)

When working with third parties such as TextMeshPro in Unity, or simply attempting to automating processes, it can come in handy to get a list characters.  
There are two button located at the top right of the glyph browser that do exactly that.  
They copy a list of either the unicode character, or its hexadecimal value into the clipboard.  The source of the list is whatever is currently being displayed in the browser, **accounting for the search criteria**.  

> If you want to export a list of all the glyph currently in your font, simply naviguate to the `Family content` > `Glyphs` group, and use either of the actions. The clipboard now contains a list of characters or code separated by a new line (\n)

Example :

