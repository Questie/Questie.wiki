## General notes on corrections

All Corrections are stored in the [Corrections folder](https://github.com/Questie/Questie/tree/master/Database/Corrections) which contains one file for every kind of correction you can do (quests, creatures, objects, and items) per supported expansion. These files correspond to the database files that are in the subfolders of the Database folder, e.g. the [Classic folder](https://github.com/Questie/Questie/tree/master/Database/Classic), and correct their content.

The reason why we don't change the database files directly is that those files are automatically generated from various sources and corrections in there might be overwritten when updating from these sources at a later point. This also allows for more human-readable corrections than counting raw DB fields in the source files. A typical line from one of the (quest) DB files looks like this:

```Lua
[7] = {"Kobold Camp Cleanup",{{197}},{{197}},1,2,77,nil,{"Kill 10 Kobold Vermin, then return to Marshal McBride."},nil,{{{6}}},nil,nil,{783},nil,nil,nil,9,nil,nil,nil,nil,nil,8,nil,nil,{{72,250}}},
```

Below you'll find some links to specific examples on how to correct certain aspects of the database in order to submit those changes as [Pull Requests](https://github.com/Questie/Questie/pulls). Some general notes apply:

* Corrections are done in Lua. You should ideally have at least a basic understanding of it or another language, but in the context of corrections the necessary structure is rather self-explanatory and can be gleaned from existing corrections.
* When adding corrections always make sure to keep the IDs in ascending order so it's easier to find a correction later.
* It is crucial to select the correct expansion for your correction.
    * Corrections made in the Classic files are also applied to every expansion as well, but may be overwritten in their files.
    * Corrections made in the TBC files are also applied to WotLK and later expansions as well, but may be overwritten in its files.
    * Corrections made in the WotLK files are also applied to Cata and later expansions as well, but may be overwritten in its files.
        * And so on...
    * This may for example mean you should make your correction in the Classic file although you are playing WotLK, because the quest you are correcting is Classic content.
    * When in doubt you can't go wrong with using the file for the expansion you are running.
* Moreover you should always use the database keys when accessing specific fields of an entry. These keys are defined in the `QuestieDB.questKeys`, `QuestieDB.npcKeys`, `QuestieDB.objectKeys`, `QuestieDB.itemKeys`, and `ZoneDB.zoneIDs` tables on top of the DB files, along with the race and class IDs et cetera listed [on the Database page](https://github.com/Questie/Questie/wiki/Database).
* Data/Quest corrections are to be marked with a `[quest] ` or `[db] ` prefix in the commit message and should show up [in this list](https://github.com/Questie/Questie/search?q=%5Bquest%5D&type=commits). The first line (minus the prefix) of a properly marked commit message will be automatically added to the changelog.
* The current state of Questie data is easiest to look up with the ingame search feature, as this includes other corrections if already present. To do this you have to enable the debug mode in Questie's advanced options, then open the My Journey window, go to the Advanced Search tab, and look up the thing involved by ID or name. Selecting the search result will show the available raw data at the end of the information in the side panel.
* After adding a correction it is necessary to recompile your database for Questie to notice the change. You can do so from the advanced options tab.

## A minimal example

The diff for a typical correction will look something like this:

```diff
diff --git a/Database/Corrections/tbcQuestFixes.lua b/Database/Corrections/tbcQuestFixes.lua
index 5771267fd..632bad169 100644
--- a/Database/Corrections/tbcQuestFixes.lua
+++ b/Database/Corrections/tbcQuestFixes.lua
@@ -497,6 +497,9 @@ function QuestieTBCQuestFixes:Load()
         [8259] = {
             [questKeys.requiredRaces] = raceIDs.ALL_HORDE,
         },
+        [8300] = {
+            [questKeys.startedBy] = {nil,nil,{1234}}, -- #4567
+        },
         [8311] = {
             [questKeys.requiredLevel] = 10,
             [questKeys.questLevel] = -1,
```

What happened here?

* The lines with a + in front were added to the `tbcQuestFixes.lua` file. That means:
    * This correction will be loaded on TBC and later expansions.
    * This correction affects a quest.
* The line with the `[8300] = {` and the line with the `},` define this as a correction for (made-up) quest 8300.
* The line starting with `[questKeys.startedBy] =` defines an overwrite of the existing data on who or what starts this quest. The key names and their data structure can be found at the top of the quest DB file.
* The `{nil,nil,{1234}},` part is the actual data payload. It means the quest isn't started by any creatures (`nil`), or any objects (`nil`), but it's started by one (`{}`) item 1234. So take care not to delete existing starters when you just want to add some additional ones, you have to add the old ones to the correction! This applies for a few other data fields as well.
    * Note the `,` after the closing brackets is semantic, so that other corrections could be added to the same quest later on the lines below.
* The `-- #4567` is an optional comment referring to the (made-up) GitHub issue/PR where this fictitious change was discussed.

## Step by Step examples for doing corrections

* [[The objective shown is at the wrong location|Example:-Misplaced-Objective]]
* [[No objectives are shown for a quest|Example:-No-Objectives]]
* [[An optional breadcrumb quest leading to a follow up|Example:-Breadcrumb-quests]]