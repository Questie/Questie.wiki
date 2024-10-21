This example explains the steps to take when investigating a quest which does not show up on the map but is available.

A quest can have different restrictions which needs to be fulfilled for it to become available. These can be:

* Reaching a specific level
* Playing a specific race
* Reaching a specific reputation level
* Completing a single pre-quest
* Completing multiple pre-quests

💡 In most cases when a quest does not show on the map, but is available and also, when it does show up, but you can not pick it up: The pre-quests needs to be fixed.

The quest we will use to explain is [Goods from Silvermoon City (ID: 9130)](https://tbc.wowhead.com/quest=9130/) which was reported during the TBC beta and was available but Questie did not show it on the map. The problem in our database often is that it has a pre-quest linked to a quest which has to be fulfilled to be unlocked. But in reality the quest pre-quest is just optional. The user who reported this issue, also noted that Questie did show the quest after fulfilling the quest [The Forsaken (ID: 9327)](https://tbc.wowhead.com/quest=9327/the-forsaken), which is a direct indicator for some messed up pre-quest data. Moreover [The Forsaken (ID: 9327)](https://tbc.wowhead.com/quest=9327/the-forsaken) is a perfect example of a breadcrumb quest as it makes you go to another NPC without any objective, just to make sure you visit that NPC and do the quest(s) of him. 


⚠️ This issue was reported for the TBC version of Questie so the example will reference the TBC database and fixes files. When fixing a Classic quest you should look in the Classic files and also add the fix to the Classic fixes file.


Below we will go through the steps to mark [The Forsaken (ID: 9327)](https://tbc.wowhead.com/quest=9327/the-forsaken) as optional pre-quest (breadcrumb) quest for [Goods from Silvermoon City (ID: 9130)](https://tbc.wowhead.com/quest=9130/).


### 1. Look at the quest data ( `tbcQuestDB.lua`) and search for the quest ID: 9130

```lua
[9130] = {"Goods from Silvermoon City",{{16187,},nil,nil,},{{16189,},nil,},10,10,512,nil,{"Deliver Quartermaster Lymel's Bill of Lading to Skymaster Sunwing in Tranquillien.",},nil,{nil,nil,nil,nil,},22549,nil,{9327,},nil,nil,nil,3433,nil,{922,3000},nil,nil,9133,128,nil,nil,},
```



### 2. Check the pre-quests

The two fields here are `preQuestSingle` and `preQuestGroup`. The latter is only relevant for a hand full of quests though. The quest on hand has the quest 9327 listed as `preQuestSingle:

```lua
{9327,},
```

💡 The user reports seems to be valid, as [The Forsaken (ID: 9327)](https://tbc.wowhead.com/quest=9327/the-forsaken) is indeed listed as non optional pre-quest for the quest at hand.


### 3. Remove the pre-quest requirement for 9130

For this we open up `tbcQuestFixes` and add the following code:

```lua
        [9130] = {
            [questKeys.preQuestSingle] = {},
        },
```

This will completely remove any pre-quest requirement for the quest [Goods from Silvermoon City (ID: 9130)](https://tbc.wowhead.com/quest=9130/).


### 4. Mark the breadcrumb quest as optional to the following one

In most cases the breadcrumb quest will not show up on the map anymore when a player completed the follow up quest. But the Journey will still show the breadcrumb quests as available in Quests by Zone. Therefore we have to mark it as explicit to the follow up quest.

For this we open up `tbcQuestFixes` again and add the following code:

```lua
        [9327] = {
            [questKeys.nextQuestInChain] = 9130,
        },
```
⚠️ If there are multiple "next quests", then you need to use `questKeys.exclusiveTo` instead of `nextQuestInChain`, because `exclusiveTo` is a table and therefore can hold multiple quests.

💡 Marking a quest as breadcrumb always requires to remove it from the pre-quest data of the follow up quest and also mark it as exclusive to the follow up quest.