Welcome to the HandyNotes - Warcraft Conquest (hn-wconquest) wiki!

Created and maintained by Sonceri of Moon Guard US. This is not perfect or a pro developer guide. But it does track how to update and add content to this addon.

See the topics in this guide to add content and map entries. The guide and content will expand as the addon grows!

## Recommended Addons

* [TextureAtlasViewer](https://www.curseforge.com/wow/addons/textureatlasviewer) (/tav) - Provides a quick way to find image options accessible by HandyNotes, searchable. See the [Art Reference](https://github.com/lorikrell/hn-wconquest/wiki/Image-Reference) for images collected through this addon.
* Coordinates addon - I recommend [Coordinates by TomCat's Tours](https://www.curseforge.com/wow/addons/coordinates).

## Recommended Websites

* [UiMapIds](https://wow.gamepedia.com/UiMapID)
* [Guide: WoW Compatible Images](https://authors.curseforge.com/forums/world-of-warcraft/tips-faqs-and-guides/215633-guide-wow-compatible-images)

## Recommended Macros

To make life easier, create a macro in WoW and add it to your bars to get the coords of your precise location. Here is the macro:

`/run z = C_Map.GetBestMapForUnit("player"); pos = C_Map.GetPlayerMapPosition(z,"player"); print(C_Map.GetMapInfo(z).name, math.ceil(pos.x*10000)/100, math.ceil(pos.y*10000)/100)`

When clicked, it will display coordinates and zone. For example: Dragonblight 46.34 69.49. This is used when adding map points.

