*This FAQ is for Classic (1.13)*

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
Are you sure it is the same quest and not another part of a quest chain? If yes make sure you have the latest Questie release installed (v4.0.13+). If you already have that version installed you should open up an issue on Github.

## 11. Questie doesn't show the quests that are started by dropped items
We have yet to think about a way how to include those items on the map. The problem is that the map would be absolutely flooded with icons for most quests.

## 12. I can't get the arrow showing
The arrow has yet to be ported to the Classic version. There was not enough time in the beta for it.

## 13. How do I move the quest tracker
Ctrl + left click

## 14. My minimap button is gone. How do I access the config?
You can always open up the config with: `/questie`

## 15. Is it possible to hide a quest manually?
Yes, with v4.0.15+ you can use "shift + leftclick" to hide a quest. But please make sure to report bugged quests so we can fix them. Unhiding is done by searching the quest in the journey (right click the questie icon).

## 16. I recreated a character with the same name and now the quests are not shown correctly
This is a known bug. To resolve this run the following commands:

```
/run Questie.db.char.complete = {}
/reload
```

## 17. Questie doesn't show up at all!
Make sure you have only 1 version of Questie installed!

## 18. Why are some exclamation marks blue?
Those mark repeatable quests.

## 19. There are exclamation marks (!) floating on my screen!
This is the new DBM HUD feature which helps you to navigate to available quests and quest objectives. You can access the config in the DBM tab of Questie.

## 20. In the config of Questie are options named `enUS-key missing!`
This happens if you have more than one Questie version. In your addon folder you should have a `Questie` and a `QuestieDev-master` folder. Remove the latter.

## 21. I have an error saying something about `Usage: NewAddon([object,] name, [lib, lib, lib, ...]): 'name' - Addon 'Questie' already exists.`
Have a look at 20. You have more than one version of Questie installed which results in such an error!

## 22. I get an error on startup about `Callbackhandler-1.0.lua:90: unexpected symbol near ...`
This indicates you are trying to use the Classic (Patch 1.13+) version of Questie on a vanilla (Patch 1.12) server. Have a look at the install guide below and grab v3.7.1 of Questie.

## 23. I get an error about "attemt to compare numer with string" when joining a group
One of your party members updated to Questie v5.1.0 and you didn't. Update to v5.1.0 as well and there won't be an error.