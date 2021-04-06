All Corrections are stored in the [Corrections folder](https://github.com/AeroScripts/QuestieDev/tree/master/Database/Corrections) which contains a file for every kind of correction you can do. The reason why we don't change the database files directly is that those files are generated and corrections in there might be overwritten at a later point.

Below you'll find some more information on how to correct specific aspects of the database to submit those changes as [Pull Request](https://github.com/AeroScripts/QuestieDev/pulls).

# Quest Corrections

If you want to correct a quest (e.g. fixing the level it requires to accept or the NPCs it is started from) you have to add those changes to [QuestieQuestFixes.lua](https://github.com/AeroScripts/QuestieDev/blob/master/Database/Corrections/QuestieQuestFixes.lua).

In the `Load` method you find some `table.insert` statements which insert quest IDs that are completely missing in the [questDB.lua](https://github.com/AeroScripts/QuestieDev/blob/master/Database/questDB.lua).

Changes to a quest are structured like this:

```lua
[7668] = { -- #1344
    [questKeys.name] = "The Darkreaver Menace",
    [questKeys.startedBy] = {{13417},nil,nil,},
    [questKeys.finishedBy] = {{13417},nil,},
    [questKeys.requiredLevel] = 58,
    [questKeys.questLevel] = 60,
    [questKeys.requiredRaces] = 178,
    [questKeys.requiredClasses] = 64,
    [questKeys.objectivesText] = {"Bring Darkreaver's Head to Sagorne Creststrider in the Valley of Wisdom, Orgrimmar."},
    [questKeys.objectives] = {nil,nil,{{18880,nil},},nil,},
    [questKeys.sourceItemId] = 18746,
    [questKeys.zoneOrSort] = 1637,
},
```

This example adds the information of the quest [The Darkreaver Menace](https://classic.wowhead.com/quest=7668/the-darkreaver-menace) which is completely missing in our DB. You can find the list of all `QuestieDB.questKeys` [here](https://raw.githubusercontent.com/AeroScripts/QuestieDev/master/Database/questDB.lua).

If you only want to fix a specific field just use the corresponding key, but make sure to check if a correction for the quest already exists. You must also watch out to not change the type of a database field. Like `finishedBy` is a table and `requiredLevel` an integer.

It is most likely helpful to check existing corrections to see how to use/fix specific aspects of a quest.

The correction of NPCs, items and objects follow the same format and it should be quite easy to adapt the above.

## Reputation levels

The table below shows the reputation values required for each standing you can get ingame. And here are some more information about [FactionIDs](https://wow.gamepedia.com/FactionID) and [StandingIDs](https://wow.gamepedia.com/API_TYPE_StandingId).

| Standing Label | Min    | Max   | Standing ID |
|----------------|--------|-------|-------------|
| Hated          | -42000 | -6000 | 1           |
| Hostile        | -5999  | -3000 | 2           |
| Unfriendly     | -2999  | -1    | 3           |
| Neutral        | 0      | 2999  | 4           |
| Friendly       | 3000   | 8999  | 5           |
| Honored        | 9000   | 20999 | 6           |
| Revered        | 21000  | 41999 | 7           |
| Exalted        | 42000  | 42999 | 8           |

## Quest Tags
If a quest has the wrong tag. [Available tags](https://wow.gamepedia.com/API_GetQuestTagInfo) for questTagCorrections in [QuestieDB.lua](https://github.com/AeroScripts/QuestieDev/blob/master/Database/QuestieDB.lua).

* [0] = "", ``-- default``
* [1] = "Group",
* [41] = "PvP",
* [62] = "Raid",
* [81] = "Dungeon",
* [83] = "Legendary",