A short summary about the [objectives](https://github.com/Questie/Questie/blob/161958ff1fd694e417fd5bf16532d236acb2b743/Database/questDB.lua#L20) field:

It is a table with indices from 1 to 6. Each index is for a different **type** of objectives, mapping to what the game API returns as objective type. To see what the API returns for a quest use [C_QuestLog.GetQuestObjectives](https://wowpedia.fandom.com/wiki/API_C_QuestLog.GetQuestObjectives).

# Index 1: creatureObjective
- The player must kill one or more specific NPC
- API type "monster"
- Example: Slay Hogger
- Correction: `[questKeys.objectives] = {{{1200}}},`

# Index 2: objectObjective
- The player must interact with one or more specific game objects
- API type "object"
- Example: Activate the portal
- Correction: `[questKeys.objectives] = {nil,{{1323,"Place a tribute at Uther's Tomb"}}},`

# Index 3: itemObjective
- The player must retrieve one or more specific items
- API type "item"
- Example: Collect 6 Wolf Meat
- Correction: `[questKeys.objectives] = {nil,nil,{{206157}}},`

# Index 4: reputationObjective
- The player must reach a specific reputation level
- API type "reputation"
- Example: Reach Friendly with Brood of Nozdormu
- Correction: `[questKeys.objectives] = {nil,nil,nil,{990,9000}},`

# Index 5: killCreditObjective
- The player must kill multiple NPCs from a range of NPCs
- API type "monster" (usually the database has some sort of "bunny" NPC linked, instead of a real one)
- Example: Slay 15 Defias. (It doesn't matter if Defias Trapper, Defias Envoker, Defias Highwayman, ...)
- Correction: `[questKeys.objectives] = {nil,nil,nil,nil,{{{27456,27463},27456,"Horde units eliminated"}}},`

# Index 6: spellObjective
- The player must learn a specific spell
- API type "spell"
- Example: Learn Renew
- Correction: `[questKeys.objectives] = {nil,nil,nil,nil,nil,{{410121}}},`

Another API type is "event", which is handled in the database field [triggerEnd](https://github.com/Questie/Questie/blob/161958ff1fd694e417fd5bf16532d236acb2b743/Database/questDB.lua#L19).

Whenever you need to link to another NPC or object, that is directly mapped to a real objective, then you can use the [extraObjectives](https://github.com/Questie/Questie/blob/161958ff1fd694e417fd5bf16532d236acb2b743/Database/questDB.lua#L43) field. An example is, when the player needs to talk to an NPC to take a flight somewhere.