All Corrections are stored in the [Corrections folder](https://github.com/Questie/Questie/tree/master/Database/Corrections) which contains one file for every kind of correction you can do (quests, creatures, objects, and items) per supported expansion.

The reason why we don't change the database files directly is that those files are automatically generated from various sources and corrections in there might be overwritten when updating from these sources at a later point. This also allows for more human-readable corrections than counting raw DB fields in the source files.

Below you'll find some more information on how to correct specific aspects of the database to submit those changes as [Pull Requests](https://github.com/Questie/Questie/pulls).

When adding corrections always make sure to keep the IDs in ascending order so it's easier to find related IDs. Moreover you should always use the database keys when accessing specific fields of an entry. These keys are `QuestieDB.questKeys`, `QuestieDB.npcKeys`, `QuestieDB.objectKeys`, `QuestieDB.itemKeys` and `ZoneDB.zoneIDs` (along with the race and class IDs listed [on the Database page](https://github.com/Questie/Questie/wiki/Database)).

Data/Quest corrections done in the past are mostly marked with a `[quest]` prefix in the commit message and should show up [in this list](https://github.com/Questie/Questie/search?q=%5Bquest%5D&type=commits).

## Step by Step examples for doing corrections

* [[The objective shown is at the wrong location|Example:-Misplaced-Objective]]
* [[No objectives are shown for a quest|Example:-No-Objectives]]
* [[An optional breadcrumb quest leading to a follow up|Example:-Breadcrumb-quests]]

