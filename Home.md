Welcome to the [HandyNotes - Warcraft Conquest](https://www.curseforge.com/wow/addons/handynotes-warcraft-conquest) (hn-wconquest) wiki!

Created and maintained by Sonceri of Moon Guard US. This is not perfect or a pro developer guide. But it does track how to update and add content to this addon.

See the topics in this guide to add content and map entries. The guide and content will expand as the addon grows!

## Recommended Addons

* [TextureAtlasViewer](https://www.curseforge.com/wow/addons/textureatlasviewer) (/tav) - Provides a quick way to find image options accessible by HandyNotes, searchable. See the [Art Reference](https://github.com/lorikrell/hn-wconquest/wiki/Image-Reference) for images collected through this addon.
* [Texture Browser](https://www.curseforge.com/wow/addons/texture-browser) for icons
* Coordinates addon - I recommend [Coordinates by TomCat's Tours](https://www.curseforge.com/wow/addons/coordinates) and a macro

## Recommended Websites

* [UiMapIds](https://wow.gamepedia.com/UiMapID) for adding zones and dungeons
* [Hex colors for WoW](https://pixelimperfectdotcom.wordpress.com/2013/09/05/all-world-of-warcraft-hex-color-codes/) & [RBG decimal colors](https://tug.org/pracjourn/2007-4/walden/color.pdf)
* [Guide: WoW Compatible Images](https://authors.curseforge.com/forums/world-of-warcraft/tips-faqs-and-guides/215633-guide-wow-compatible-images)
* [WoW Icons](https://www.wowhead.com/icons)

## Recommended Macros

To make life easier, create a macro in WoW and add it to your bars to get the coords of your precise location. Here is the macro:

`/run z = C_Map.GetBestMapForUnit("player"); pos = C_Map.GetPlayerMapPosition(z,"player"); print(C_Map.GetMapInfo(z).name, math.ceil(pos.x*10000)/100, math.ceil(pos.y*10000)/100)`

When clicked, it will display coordinates and zone. For example: Dragonblight 46.34 69.49. This is used when adding map points.

![](http://gamerchic.org/warcraft-conquest/assets/images/handy/handy1.png)

![](http://gamerchic.org/warcraft-conquest/assets/images/handy/icons-list1-1.png)

[Icon List 1.0.1](http://gamerchic.org/warcraft-conquest/assets/images/handy/icons-list.png)

## About This Dork

I'm Sonceri MG-US Horde Hunter (also play Vailren, so many hunters). For art and twitter, I'm Loriolio, used to go by Yanamari. If you see the repo or follow my art, I am Lori Krell. Nice to meet ya!

I am a Senior Tech Writer at Riot Games, delving into API docs, how to guides, etc. Been playing WoW since vanilla beta. Been writing addons only since June 2020. Been DMing and writing with Warcraft Conquest for almost a year. I love graphics, art, and now building ingame stuff for DMs and Players!

My GOAL: TRP3 Extended Campaigns + HandyNotes maps working together to give players incredible experiences!

### How the Sausage is Made

* HandyNotes - THIS WIKI! HI!
* [TRP3 Campaign How To](https://docs.google.com/document/d/1K9PPYNlxJewAzj_vjUgnJjqwFeddC6utznpOMMM94OY) in progress
* [Homebrewery Warcraft Templates](https://homebrewery.naturalcrit.com/user/sonceri)
* [Warmachine Vehicle Battles](https://docs.google.com/document/d/14AALFTBokze8lDjK50nEODHhbgbj3ZNhvFIKiJbWEeM) how to run these using Maxen's awesome stuff
* Various Photoshop goodies, ping me