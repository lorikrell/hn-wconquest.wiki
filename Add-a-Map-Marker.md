Time to do the FUN stuff! Adding entries is so much fun! You will edit files saved in the *data* folder. For this example, I am using the *data-northrend.lua* file. You can add more, but that will require more additions and code updates (see [Add New Map File](#add-new-map-file)).

Event types:

![](http://gamerchic.org/warcraft-conquest/assets/images/handy/event-types.png)

1. Come up with a location, or find one that already exists in game! For this example, I am adding an event entry.
2. Log in to WoW and roam to a place you want to use. I head to the Carrion Fields of Dragonblight. There is a ruined keep with a horrid abomination inside. Great place to hold an event!
3. Come up with event specifics: name, number of people attending, date/time, etc. 
4. Click the coordinates macro. I get 85.66 47.35. Time to add the event.
5. Scroll to Dragonblight section of code, under the Events group. You want to add the following content:

    * 8 digit coordinates - Location to display the icon on the map
    * label - Name of the event
    * icon for event - Add an event icon as true, choose ONE of the following:
        
        * event = [boolean], -- ICON event location
        * battle = [boolean], -- ICON battle event location
        * naval = [boolean], -- ICON water/vehicle fight location
        * horror = [boolean], -- ICON horror event location
        * magic = [boolean], -- ICON magic investigation event location
        * medic = [boolean], -- ICON medical event location
        * report = [boolean], -- ICON escort/report event location
        * stealth = [boolean], -- ICON stealth/scout event location 
        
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
