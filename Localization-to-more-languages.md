You can create addons with additional languages for Questie. Some Questie strings with quest items or NPCs won't be translated yet, see [PR #5204](https://github.com/Questie/Questie/pull/5204) and [Issue #5199](https://github.com/Questie/Questie/issues/5199)

To add your translations to Questie, create a global table `QUESTIE_LOCALES_OVERRIDE` containing the following fields:
* QUESTIE_LOCALES_OVERRIDE.locale — your locale's code ('enUS', 'deDE', etc)
* QUESTIE_LOCALES_OVERRIDE.localeName — your locale's name ('English', 'Deutsch', etc)
* QUESTIE_LOCALES_OVERRIDE.translations — overrides for Questie's values from [Translation folder](https://github.com/Questie/Questie/tree/master/Localization/Translations).
* QUESTIE_LOCALES_OVERRIDE.itemLookup — overrides for Questie's itemLookup values from [lookups folder](https://github.com/Questie/Questie/tree/master/Localization/lookups)
* QUESTIE_LOCALES_OVERRIDE.npcNameLookup — overrides for Questie's npcNameLookup values from [lookups folder](https://github.com/Questie/Questie/tree/master/Localization/lookups)
* QUESTIE_LOCALES_OVERRIDE.objectLookup — overrides for Questie's objectLookup values from [lookups folder](https://github.com/Questie/Questie/tree/master/Localization/lookups)
* QUESTIE_LOCALES_OVERRIDE.questLookup — overrides for Questie's questLookup values from [lookups folder](https://github.com/Questie/Questie/tree/master/Localization/lookups)

***
`QUESTIE_LOCALES_OVERRIDE.translations` should be a dictionary, where key is the original string, and value — your translation.

Example:
```lua
QUESTIE_LOCALES_OVERRIDE.translations = {
  ["Objects"] = "Об'єкти", 
  ["Objective"] = "Ціль"
}
```

`QUESTIE_LOCALES_OVERRIDE.itemLookup`, `QUESTIE_LOCALES_OVERRIDE.npcNameLookup`, `QUESTIE_LOCALES_OVERRIDE.objectLookup` and `QUESTIE_LOCALES_OVERRIDE.questLookup` should be a function that returns a dictionary, where key is ID, and value — your translation. 

Example:
```lua
QUESTIE_LOCALES_OVERRIDE.itemLookup = loadstring([[return {
  [31] = "Alte Löwenstatue",
  [32] = "Versunkene Truhe"
}]])
QUESTIE_LOCALES_OVERRIDE.npcNameLookup = loadstring([[return {
  [3] = {"Fleischfresser",nil},
  [54] = {"Corina Steele","Waffenschmiedin"}
}]])
QUESTIE_LOCALES_OVERRIDE.objectLookup = loadstring([[return {
  [31] = "Alte Löwenstatue",
  [32] = "Versunkene Truhe"
}]])
QUESTIE_LOCALES_OVERRIDE.questLookup = loadstring([[return {
[2] = {"Klaue von Scharfkralle", {"Bringt Senani Donnerherz in der Silberwindzuflucht die Klaue von Scharfkralle."}},
}]])
```

***
### Available translations:
[Ukrainian (Classic Era/SoD/TBC only)](https://www.curseforge.com/wow/addons/questie-translation-ukrainian)
