On this page you can find some additional information about the database Questie uses.

# Database Fields

All the keys of a database are listed on top the corresponding files named like `questKeys`. Those keys explain what the information of a field is used for and of what type a field is.

# Bitmask values

Questie stores some information as binary values for some (unknown/historical) reason. The following tables translate the values which you can find in the `questDB.lua` for example. Combinations of those bitmasks are calcualted via a disjunction (you can use [this JSFiddle](https://jsfiddle.net/o5tu4vn9/2/) for testing combinations).

## Races

| Race     | Value |
| ---------|:-----:|
| Human    | 1     |
| Orc      | 2     |
| Dwarf    | 4     |
| Nightelf | 8     |
| Undead   | 16    |
| Tauren   | 32    |
| Gnome    | 64    |
| Troll    | 128   |
| Alliance | 77    |
| Horde    | 178   |
| All      | 255   |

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
