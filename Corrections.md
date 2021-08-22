All Corrections are stored in the [Corrections folder](https://github.com/AeroScripts/QuestieDev/tree/master/Database/Corrections) which contains a file for every kind of correction you can do. The reason why we don't change the database files directly is that those files are generated and corrections in there might be overwritten at a later point.

Below you'll find some more information on how to correct specific aspects of the database to submit those changes as [Pull Request](https://github.com/AeroScripts/QuestieDev/pulls).

When adding corrections always make sure to keep the IDs in acending order so it easier to find related IDs. Moreover you should always use the database keys when accessing specific fields of an entry. These keys are `QuestieDB.questKeys`, `QuestieDB.npcKeys`, `QuestieDB.objectKeys`, `QuestieDB.itemKeys` and `ZoneDB.zoneIDs` (along with the race and class IDs listed [on the Database page](https://github.com/Questie/Questie/wiki/Database).

Data/Quest corrections done in the past are mostly marked with a `[quest]` prefix in the commit message and should show up [in this list](https://github.com/Questie/Questie/search?q=%5Bquest%5D&type=commits).

## Step by Step examples for doing corrections

* [The objective shown is at the wrong location](https://github.com/Questie/Questie/wiki/Example:-Misplaced-Objective)
* [No objectives are shown for a quest](https://github.com/Questie/Questie/wiki/Example:-No-Objectives)

