On this page you can find some additional information about the database Questie uses.


# Database Fields

There are four major databases which contain most of the data Questie requires. These are:

* Quest database
* NPC database
* Object database
* Item database

For all of these databases there are tables which explain the fields they contain. For example you can find the quest database keys (named `QuestieDB.questKeys`) in the [questDB.lua](https://github.com/Questie/Questie/blob/master/Database/questDB.lua). These keys should also be used when doing [Corrections](https://github.com/Questie/Questie/wiki/Corrections).


# Bitmask values

Questie stores some information as binary values. The following tables translate the values which you can find in the [questDB.lua](https://github.com/Questie/Questie/blob/master/Database/questDB.lua) for example. Combinations of those bitmasks are calcualted via a disjunction (you can use [this JSFiddle](https://jsfiddle.net/o5tu4vn9/2/) for testing combinations).

## Races

You can use the `QuestieDB.raceKeys` to work with these values.

| Race                 | Value |
| ---------------------|:-----:|
| Human                | 1     |
| Orc                  | 2     |
| Dwarf                | 4     |
| Nightelf             | 8     |
| Undead               | 16    |
| Tauren               | 32    |
| Gnome                | 64    |
| Troll                | 128   |
| Blood Elf (TBC only) | 512   |
| Draenei (TBC only)   | 1024  |
| Alliance             | 77 (1101 for TBC)  |
| Horde                | 178 (690 for TBC)  |
| All                  | 255 (2047 for TBC) |

## Classes

| Class    | Value |
| ---------|:-----:|
| Warrior  | 1     |
| Paladin  | 2     |
| Hunter   | 4     |
| Rogue    | 8     |
| Priest   | 16    |
| Shaman   | 64    |
| Mage     | 128   |
| Warlock  | 256   |
| Druid    | 1024  |
