# FAQ for Classic (1.13)

**--> IMPORTANT: Always make sure you have the latest version of Questie installed!**

**--> IMPORTANT 2: Try to disable all addons except Questie to see if your issue is really caused by Questie!**

## 1. Questie doesn't show anything on the map/minimap
Follow the [installation guide](https://github.com/AeroScripts/QuestieDev/wiki/Installation-Guide) and make sure to grab the latest release!

## 2. Questie still doesn't show anything
Did you restarted the WoW client? If yes, message us in #general on [Discord](https://discord.gg/phKnHVu).

## 3. Questie shows icons on the minimap but not the world map
This is likely because of a conflict with another addon. Make sure you have the latest version installed. If not try to disable all addons except Questie and see if that works. If you find conflicts let us know in #general on [Discord](https://discord.gg/phKnHVu) or create an [issue](https://github.com/AeroScripts/QuestieDev/issues).

## 4. Questie doesn't show an available quest even though I can accept it
This is most likely because of a nasty bug. Try `/reload`.
Fixing this bug is priority no. 1 atm. If that doesn't help our database data might be corrupted, so write us about it in #general on [Discord](https://discord.gg/phKnHVu) or open an [issue](https://github.com/AeroScripts/QuestieDev/issues).

## 5. Questie shows available quests at the wrong position
Same as 4.

## 6. How do I turn off auto accept/turn-in of quests?
This is not done by Questie! Addons known doing this are: AAP, Leatrix, Quest Codex.

## 7. The Questie icons on the map are green
Have another look at the installation guide. Your folder paths are incorrect.

## 8. The map positions of the Questie icons are totally messed up
This is most likely because of a conflict with another addon. If you use GatherMate2 make sure to update to v4.0.16.

## 9. I see a message saying "Quest Missing:" and can't get rid of it
This message comes from the AAP addon. Disable it or pickup the quest to fix it.

## 10. Questie shows a quest that I already completed
Are you sure it is the same quest and not another part of a quest chain? If yes make sure you have the latest Questie release installed (v4.0.13+). If you already have that version installed you can try the following command (**it will reset your journey**):

```
/run Questie.db.char.complete = {}
/reload
```

## 11. Questie doesn't show the quests that are started by dropped items
We have yet to think about a way how to include those items on the map. The problem is that the map would be absolutely flooded with icons for most quests.

## 12. Questie shows a profession quest for a profession I don't have
We don't check the professions a player has yet. It will be included in future versions.

## 13. I can't get the arrow showing
The arrow has yet to be ported to the Classic version. There was not enough time in the beta for it.

## 14. Questie doesn't add accepted quests automatically to the quest tracker
The tracker has yet to be ported to the Classic version. There was not enough time in the beta for it.

## 15. I can't move the quest tracker
Have a look at 14.

## 16. The tracker only allows 5 quests to be tracked
Have a look at 15.

## 17. My minimap button is gone. How do I access the config?
You can always open up the config with: `/questie`

## 18. Is it possible to hide a quest manually?
No. With the changes to the Blizzard API this should never be needed, but it might be included in a future version.

## 19. I recreated a character with the same name and now the quests are not shown correctly
This is a known bug. To resolve this run the following commands (**it will reset your journey**):

```
/run Questie.db.char.complete = {}
/reload
```
