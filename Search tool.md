At the top of the Glyph browser is a small search bar -- it's actually much more useful that its looks.  

> In order to search through all known & indexed glyphs, make sure to select `Quick access` > `All glyphs` within the content inspector.

## Search terms
Search terms can be either or both :
- Single, space separated characters (A B c)
- Regular search terms (Circle Square)
- It is not case sensitive.

### Searching using character descriptive names
When including terms, the search looks through descriptive unicode names.  
> Note that descriptive names are ruled out from the search when the terms only contain single characters

This means you can search for things like `circle`, `square`, `domino`, `round`, `pangram`, `letter` etc!  
This is especially useful if you're looking to include iconic characters within a font but want to retain as much of the Unicode semantic as possible (i.e, controller icons).  
Most of the 'useful' text & titles can be selected & copy-pasted within the app.

<p align="center" width="100%"><img width="100%" src="https://raw.githubusercontent.com/Nebukam/mkfont/main/assets-dev/docs/searchey.gif"></p> 

## Search modifiers
### - Decomposition
When enabled, the search will include all decomposition characters related to the initial search result.  
Decomposition results are *not* limited to the currently selected range in the glyph browser.  

### - Exist
When enabled, the search results will only return glyphs that currently exist within your font.