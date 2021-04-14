This example explains the steps to take when investigating a quest for which "misplaced objectives" are shown on the map.


We will use the quest [Finding the Source (ID: 974)](https://classic.wowhead.com/quest=974/finding-the-source) in Un'Goro Crater. For this quest you need to find the hottest area of Fire Plume Ridge.

⚠️ This issue was reported for the Classic version of Questie so the example will reference the classic database and fixes files. When fixing an TBC quest you should look in the TBC files and also add the fix to the TBC fixes file.


### 1. Grab the objective of the quest which we can find in the quest database `classicQuestDB.lua`

```lua
[974] = {"Finding the Source",{{10302,},nil,nil,},{{10302,},nil,},51,55,0,nil,{"Krakle in Un'Goro Crater wants you to find the hottest area of Fire Plume Ridge.","Whenever you find a hot spot, right click the thermometer to check the temperature. Keep looking until you find the hottest one.",},nil,{{{10541,"Find the hottest area of Fire Plume Ridge"},},nil,nil,nil,},12472,nil,nil,nil,nil,nil,490,nil,nil,nil,nil,980,nil,nil,nil,},
```

The objectives for this quest are: `{{{10541,"Find the hottest area of Fire Plume Ridge"},},nil,nil,nil,},`. Since only the first entry of the objective table is filled the quest has an NPC objective: `{{10541,"Find the hottest area of Fire Plume Ridge"},},`


### 2. Check the NPC database (`classicNpcDB.lua`) for the linked NPC 10541

```lua
[10541] = {'Krakle\'s Thermometer',42,42,1,1,0,{[490]={{53.95,55.21},{45.46,48.53},{54.04,47.59},{48.08,53.34},{49.71,45.64},},},nil,490,nil,nil,35,"AH",nil,0,},
```

As we can see the NPC has multipe spawns listed. From checking [the wowhead comments](https://classic.wowhead.com/quest=974/finding-the-source#comments:id=2944147) we know that the hottest spot is at 49,45. But our database shows all the spots where you can use the quest item even though just the hottest spot gives any quest progress.


### 3. Update the NPC spawns (`classicNpcFixes.lua`)

We search the file for the ID 10541, but don't find an entry for it. Therefore we scroll to the correct place to add the entry for the ID (the entries are in ascending order). To correct the spawn we simply override the full spawn enty by using the `npcKeys.spawns` key:

```lua
        [10541] = {
            [npcKeys.spawns] = {[zoneIDs.UN_GORO_CRATER]={{49,45},},}, -- #2055
        },
```

💡 This fix will remove all the objective locations which don't help when progressing the quest, by overriding the spawns for the objective NPC.