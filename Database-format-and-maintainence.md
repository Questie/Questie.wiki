# WARNING, PAGE IS OBSOLETE

This page is left here for archival purposes, information may or may not be outdated.

At the core of Questie is it's convoluted database. This page is here to explain how it works, and how to update and maintain it.


# Data format
### **Root reference table (addendum.lua, zone.lua)**
**_QuestieLevLookup_**

_QuestieLevLookup[questname][descriptiontext] = questhash_

- This table is used to get the quest hash. However, it's used in a slightly nonstandard way. Normally, the quest will directly match [questname][descriptiontext]. However if it doesn't, there is a loop that does string distance calculations to every [descriptiontext] in the [questname] table, finding the closest match. Sometimes there are multiple identical [descriptiontext] for a quest; in those cases only the last instance of each unique [descriptiontext] is used due to how lua tables work.


**_QuestieHashMap_**

_QuestieHashMap[questhash] = questmetadata_
- This is where the quest metadata is stored, it's used to get the name of the NPC that completes a quest and the npc/object/item that starts it. It also stores the data for required(race/class/quests/skill/reputation/level)
- Requirements are stored as follows: (integers, each bit represents a value) rr = required races, rc = required classes, rs = required skills, rq = required quest complete, level = required player level
- The level of the quest is stored as questLevel with suffixes that indicate the type of quest. + = Elite, PVP = PVP, R = Raid, D = Dungeon


**_QuestieZoneLevelMap_**

_QuestieZoneLevelMap[uniquezoneid][level] = table of quest hashes that require 'level' in 'uniquezoneid'_
- This table is used to get the available quests


**_QuestieZones_**

_QuestieZones[mapfilename] = {uniqueid, BC continent, BC zone, Vanilla contient, Vanilla zone};_
- This table is mainly used to get the uniqueid for a zone, the value used throughout the rest of the database when referencing coordinates.


**_QuestieZoneIDLookup_**

_QuestieZoneIDLookup[uniqueid] = {uniqueid, BC continent, BC zone, Vanilla contient, Vanilla zone};_
- This is basically the same as QuestieZones, only with uniqueid as the key.


### **Objective tables (monsters.lua, items.lua, objects.lua, events.lua)**
- The objective tables are used to get the coordinates of objectives, based on the objective text and type. The basic format is type[objectivetext] = table.

**_Coordinate format_**
- The coordinates referenced in these tables are formatted as follows: {unique zone id, x, y, unused}

# Maintainence
- Coming soon, im lazy

