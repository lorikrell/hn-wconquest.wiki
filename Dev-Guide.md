# Guide to Modifying this Addon

Created and maintained by Sonceri. This is not perfect or a pro developer guide. But it does track how to update and add content.
Preview this file with a markdown viewer for easier to read.

**Recommended Addons:** 

* TextureAtlasViewer (/tav) - Provides a quick way to find image options accessible by HandyNotes, searchable
* Coordinates addon - I recommend Coordinates by TomCat's Tours.

**Recommended Macro:** 

To make life easier, create a macro in WoW and add it to your bars to get the coords of your precise location. Here is the macro:

`/run z = C_Map.GetBestMapForUnit("player"); pos = C_Map.GetPlayerMapPosition(z,"player"); print(C_Map.GetMapInfo(z).name, math.ceil(pos.x*10000)/100, math.ceil(pos.y*10000)/100)`

When clicked, it will display coordinates and zone. For example: Dragonblight 46.34 69.49. This is important later.

## Add Map Icon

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

## Add a Map Marker

Time to do the FUN stuff! Adding entries is so much fun! You will edit files saved in the *data* folder. For this example, I am using the *data-northrend.lua* file. You can add more, but that will require more additions and code updates (see [Add New Map File](#add-new-map-file)).

1. Come up with a location, or find one that already exists in game! For this example, I am adding an event entry.
2. Log in to WoW and roam to a place you want to use. I head to the Carrion Fields of Dragonblight. There is a ruined keep with a horrid abomination inside. Great place to hold an event!
3. Come up with event specifics: name, number of people attending, date/time, etc. 
4. Click the coordinates macro. I get 85.66 47.35. Time to add the event.
5. Scroll to Dragonblight section of code, under the Events group. You want to add the following content:

    * 8 digit coordinates - Location to display the icon on the map
    * label - Name of the event
    * icon for event - Add an event icon as true
    * npc - Name(s) of the Dungeon Master
    * eventtype - What the event is
    * attendee - Number size for the event
    * schedule - Date and time
    * text - Description for the event
    * phasing - Any phasing they need to know about
    * aevent / hevent / nevent - Indicates the faction and adds a color to the DM name

6. I start with coords. Just enter the numbers across as shown when using the macro: 85.66 47.35 becomes `[85664735]`. It's a battle event (so add `battle = true`), run by Sonceri, in game. Some horror will be involved, so let's warn players. 

    ```
    [85664735] = { label = "Culling of Carrion",     battle = true, npc = "Sonceri, Horde", text = "Within the hollows of Carrion Fields, a fetid lord and its spies watch too closely. End their forces and learn what you can of their plans.", eventtype = "Battle, scouting, and horror", attendee = 10, schedule = "Monday, Sept 7th, 8pm", },
    ```

7. If I want to change the icon, I can add a different one by adding an atlas and scale to the entry. But to keep things easy for players, not doing that.

Here are a few examples!

```
[48787824] = { label = "Risen Kraken of Moa'ki",    naval = true, npc = "Vehicle Battle Team", text = "(Example) Coalition forces seek landfall in the bay, facing off with risen dead and krakens.", eventtype = "Vehicle battle, Discord", attendee = 15, schedule = "Monday, Sept 7th, 8pm", nevent= true,},

[85664735] = { label = "Culling of Carrion",        battle = true, npc = "Sellony", text = "(Example) Within the hollows of Carrion Fields, a fetid lord and its spies watch too closely. End their forces and learn what you can of their plans.", eventtype = "Battle, scouting", attendee = 10, schedule = "Tuesday, Sept 8th, 8pm", aevent = true, },

[55853751] = { label = "Frost Wyrm Flights",        battle = true, npc = "Sonceri", text = "(Example) For the coming battles, we need stronger forces. Rally and collect the bones of dragons, and protect the necromancers to raise a legion of flights!", eventtype = "Battle, supplies, escort", attendee = 20, schedule = "Wednesday, Sept 9th, 8pm", hevent = true, },
```

## Add New Map File

Files affected:

* *data\load_data.xml* - Add the new file to this one to load
* *const\const-zones.lua* - Add new zone names and numbers. See https://wow.gamepedia.com/UiMapID for ids.
* *const\const-text.lua* - Add zone info from const-zones.lua here

To add a new file for a Continent:

1. Create a new file in the *data* folder. For example: *data-pandaria.lua*.
2. You can copy and paste the content from the *data-northrend.lua* file and just edit that content. Each section of entries will be grouped by zone. You will need to edit the logic at the end for the new zones, or if adding a zone. Add entries later.
3. Open *data\load_data.xml* and add the file to be loaded. Save changes.
4. Open *data\const-zones.lua* and add the zone IDs for the new locations. See https://wow.gamepedia.com/UiMapID for ids and review the file for examples. Save changes.
5. Open *const\const-text.lua* and copy/paste the zone changes in this file from *const-zones.lua*. Save changes.

More coming soon!
