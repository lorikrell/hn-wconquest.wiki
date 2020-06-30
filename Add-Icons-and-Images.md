This guide adds icons and images:

* [Add an Atlas Icon](#add-an-atlas-icon)
* [Add a Custom Image Icon](#add-a-custom-image-icon)

**Recommended Macro:** 

To make life easier, create a macro in WoW and add it to your bars to get the coords of your precise location. Here is the macro:

`/run z = C_Map.GetBestMapForUnit("player"); pos = C_Map.GetPlayerMapPosition(z,"player"); print(C_Map.GetMapInfo(z).name, math.ceil(pos.x*10000)/100, math.ceil(pos.y*10000)/100)`

When clicked, it will display coordinates and zone. For example: Dragonblight 46.34 69.49. This is important later.

## Add an Atlas Icon

You will need to update the following files:

* *const\const-icons.lua* - Add the image here with a `point.name` and scale. This sets the icon as a point at the coordinates when you use `name = true,` in the entry.
* *utils\utils-points.lua* - Add entries to associate the `point.name` with a `show_XXXX` entry. This affects loading the icon in the minimap and main map. You can reuse the new icon name as a new show entry. For example: `point.alliance` is a marker, `show_alliance` has all alliance markers associated to it.
* *const\const-options.lua* - Add an entry for the new `show_XXXX` you added. You do not need to change this file if you associated the new icon to an existing show entry.

You also need an Atlas icon entry. Use square images as HandyNotes will force resize all images into a square shape.

To add a new map icon entry using an [Atlas image](#art-references):

1. Open *const\const-icons.lua*.
2. In the `-- Image constants.` section, add an entry with an icon name, atlas image name, and scale:
    `t.name    = atlas("atlas-file-name",   #.##);`
    For example:
    `t.neutral    = atlas("ShipMissionIcon-Bonus-Map",   3.00);`

    When you use the icon for an entry, you just enter `name = true,`. For example: `neutral = true,`

3. Save changes. 
4. Open *utils\utils-points.lua*.
5. Go to the `-- ADD ICON` comment in code.
6. Add an entry for your `t.name` with a point and a show. The point sets this as a location to show on the map. The show adds an option for a player to select in the addon to show those icons on the map! 

    Use the following format:

    `elseif point.name        and (ns.db.show_name  or custom)         then texture = t.name`

    This example adds the naval icon and associates it to show_event:

    `elseif point.naval        and (ns.db.show_event  or custom)         then texture = t.naval`

7. Go to the `-- SHOWING ICONS` comment in code. Time to show the icon! 
8. Add an entry using the following format:

    `if ns.db.show_name   and point.name   then show = true; end;`

    For example, a naval icon location loads if `show_event` (player has this selected as showing) and `point.naval`  are true. 

    `if ns.db.show_event   and point.naval   then show = true; end;`

9. In the `if ns.db.show_misc` lines, add an entry to not show it as part of `misc`. For example: `and not point.naval`.
10. Save changes.

If you added a new show entry, like adding an option for players to display a set of icons for Fortifications, then also do the following:

1. Open *const\const-options.lua*.
2. In the `-- default value table` section, set the default behavior for the `show_name` entry you created. If true, it will display on maps as default. For example: `show_event = true,` will display all icons associated with events.
3. In the `-- Locations to show ` section, add an entry for the UI option to display your group. Here is an example for events:

    `show_event    = { type = "toggle", name = "Events",   order = 427, desc = "Show event locations for campaigns",  },`

    Make sure to update the order, which controls where it displays in the Addon window in WoW. Players will see a selector using the `name` and `desc`.

4. Save changes.

## Add a Custom Image Icon

You will need to update the following files:

* *const\const-icons.lua* - Add the image here with a `point.name` and scale. This sets the icon as a point at the coordinates when you use `name = true,` in the entry.
* *utils\utils-points.lua* - Add entries to associate the `point.name` with a `show_XXXX` entry. This affects loading the icon in the minimap and main map. You can reuse the new icon name as a new show entry. For example: `point.alliance` is a marker, `show_alliance` has all alliance markers associated to it.
* *const\const-options.lua* - Add an entry for the new `show_XXXX` you added. You do not need to change this file if you associated the new icon to an existing show entry.

You also need a custom image. Let's get started!

### Create a Custom Image

The file must be square with dimensions of a power of two. Recommended sizes: 64x64, 128x128, 256x256.

The file must be targa (.tga) saved as 32 bits/pixel. This automatically adds a masking to transparent background images. GIMP is extremely easy to use to create these files right out of the box. For helpful information, see [Guide: WoW Compatible Images](https://authors.curseforge.com/forums/world-of-warcraft/tips-faqs-and-guides/215633-guide-wow-compatible-images).

Save the file in the [\Art folder](https://github.com/lorikrell/hn-wconquest/main/Art).

### Create an Icon

To add a new map icon entry using a custom image:

1. Open *const\const-icons.lua*.
2. In the `-- Image constants.` section, add an entry with an icon name, atlas image name, and scale:
    `name = {icon = "Interface\\AddOns\\HandyNotes_WarcraftConquest\\Art\\file-name.tga", scale = #.##,};`
    For example:
    `tank = { icon = "Interface\\AddOns\\HandyNotes_WarcraftConquest\\Art\\alliance-tank.tga", scale = 3.50,};`

    When you use the icon for an entry, you just enter `name = true,`. For example: `tank = true,`

3. Save changes. 
4. Open *utils\utils-points.lua*.
5. Go to the `-- ADD ICON` comment in code.
6. Add an entry for your `name` with a point and a show. The point sets this as a location to show on the map. The show adds an option for a player to select in the addon to show those icons on the map! 

    Use the following format:

    `elseif point.name        and (ns.db.show_name  or custom)         then texture = name`

    This example adds the naval icon and associates it to show_event:

    `elseif point.tank        and (ns.db.show_vehicles  or custom)         then texture = tank`

7. Go to the `-- SHOWING ICONS` comment in code. Time to show the icon! 
8. Add an entry using the following format:

    `if ns.db.show_name   and point.name   then show = true; end;`

    For example, a naval icon location loads if `show_event` (player has this selected as showing) and `point.naval`  are true. 

    `if ns.db.show_vehicles   and point.tank   then show = true; end;`

9. In the `if ns.db.show_misc` lines, add an entry to not show it as part of `misc`. For example: `and not point.tank`.
10. Save changes.

If you added a new show entry, like adding an option for players to display a set of icons for Fortifications, then also do the following:

1. Open *const\const-options.lua*.
2. In the `-- default value table` section, set the default behavior for the `show_name` entry you created. If true, it will display on maps as default. For example: `show_event = true,` will display all icons associated with events.
3. In the `-- Locations to show ` section, add an entry for the UI option to display your group. Here is an example for events:

    `show_event    = { type = "toggle", name = "Events",   order = 427, desc = "Show event locations for campaigns",  },`

    Make sure to update the order, which controls where it displays in the Addon window in WoW. Players will see a selector using the `name` and `desc`.

4. Save changes.