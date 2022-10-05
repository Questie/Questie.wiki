This example explains the steps to take when investigating a quest for which no objectives are shown on the map/on any mobs.


The quest we will use to explain is [An Ambitious Plan (ID: 9383)](https://tbc.wowhead.com/quest=9383/an-ambitious-plan) which was reported during the TBC beta and did not show any objectives.

⚠️ This issue was reported for the TBC version of Questie so the example will reference the TBC database and fixes files. When fixing a Classic quest you should look in the Classic files and also add the fix to the Classic fixes file.

For this quest you need to collect [Glowing Sanctified Crystal (ID: 23442)](https://tbc.wowhead.com/item=23442/glowing-sanctified-crystal), which you grab the object [Glowing Crystal (ID: 181574)](https://www.wowhead.com/object=181574/glowing-crystal) (retail link as tbc.wowhead does not have information about this object yet).

The problem with this object (as read [in the wowhead comments](https://tbc.wowhead.com/quest=9383/an-ambitious-plan#comments:id=19358)) is, that it spawns once you kill the NPC [Uncontrolled Voidwalker (ID: 16975)](https://tbc.wowhead.com/npc=16975/uncontrolled-voidwalker).

As with most "no objective locations shown" issues the following pattern is the best to start the investigation:


### 1. Look at the quest data ( `tbcQuestDB.lua`) and search for the quest ID: 9383

```lua
[9383] = {"An Ambitious Plan",{{17006,},nil,nil,},{{17006,},nil,},61,63,1101,nil,{"Use the Sanctified Crystal against a wounded Uncontrolled Voidwalker and return to Elsaana at the Temple of Telhamat.",},nil,{nil,nil,{{23442,nil},},nil,},23417,nil,nil,nil,nil,nil,3483,nil,nil,nil,nil,nil,128,nil,nil,},
```


### 2. Check the objectives

The objective is always a table with five entries (`{nil,nil,nil,nil,nil}` if it is empty) and is entry 10 in the quest database.

```lua
{nil,nil,{{23442,nil},},nil,nil,}
```
Since the third entry is filled the objective is of type "item" (check `QuestieDB.questKeys` for the objective structure)

💡 We now know the quest has an objective listed in our database. Since no locations are shown on the map the item is most likely not linked to an object or an NPC.


### 3. Look at the item data found in `tbcItemDB.lua`

```lua
[23442] = {'Glowing Sanctified Crystal',1024,nil,nil,1,0,0,12,0,nil,{181574,},nil,nil,nil,},
```
You can find the drops (npcDrop, objectDrop) towards the end. For this item there is an entry for the objectDrop: `{181574,}`

💡 We now know that the item has an object as source linked


### 4. Check the `tbcObjectDB.lua` for the linked object: 181574

```lua
[181574] = {"Glowing Crystal",nil,nil,nil,0,},
```
This object entry has no spawn data entries, which is the reason why no objectives are shown for the quest. Thing is, that (as we know from the wowhead comment) the object spawns when killing [Uncontrolled Voidwalker (ID: 16975)](https://tbc.wowhead.com/npc=16975/uncontrolled-voidwalker) so they don't really "spawn" themself, which is the reason why there is no spawn data in our database.

💡 We now have two possibilties to fix this issue: 1) Copying over the spawns from the NPC to the object and 2) adding the NPC as npcDrop to the item

Option 1) has the drawback that no tooltips are shown on the NPCs, which is a bit confusing as it does to hint, that you have to kill the NPCs.
Option 2) has the drawback that it might be misleading that the item can directly be looted from the NPCs.

➡️ Option 2 should be choosen as it shows objectives on the map and also a tooltip on the NPCs + objects


### 5. Fixing the item and add the NPC as drop source of it. We open the `tbcItemFixes.lua` and search for the item: 23442 

In this case we already find an entry for this item ID:

```lua
        [23442] = {
            [itemKeys.npcDrops] = {16975},
        },
```

💡 This entry already includes the fix we want to add, which either means the user reporting this issue was using an outdated version or the fix will be included in the next release.


### 6. Check that the NPC has spawns listed (`tbcNpcDB.lua`)

```lua
[16975] = {'Uncontrolled Voidwalker',3984,4126,60,61,0,{[3483]={{50.11,83.23},{49.02,81.49},{50.46,84.29},{46.37,84.94},{46.54,83.81},{46.37,83.07},{44.31,81.89},{43.69,85.18},{43.14,86.05},},},nil,3483,nil,nil,954,nil,nil,0,},
```
Spawn data (and waypoints) always has the format of `{[zoneID]={{X coord, Y coord},...},}` which makes them quite easy to spot.

💡 We now know that the NPC has indeed spawn data and is already linked to the item required for the quest. Therefore the issue can be marked as resolved without any further changes.