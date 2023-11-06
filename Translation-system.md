## Questie UI translations

### Definition of a translation

All of Questie's own interface is translated in the files found in the [Questie/Localization/Translations](https://github.com/Questie/Questie/tree/master/Localization/Translations) directory. The file structure there is somewhat related to the file structure of the code using the translations, but in the end arbitrary. You could put all the translations into one single file and achieve the same results.

A typical translation in one of those files will look like this:

```lua
["English text"] = {
    ["ptBR"] = "Brazilian text",
    ["ruRU"] = "Russian text",
    ["deDE"] = false,
    ["koKR"] = "Korean text",
    ["esMX"] = "Mexican text",
    ["enUS"] = true,
    ["zhCN"] = "Chinese text",
    ["zhTW"] = "Taiwanese text",
    ["esES"] = "Spanish text",
    ["frFR"] = "French text",
},
```

There are two things of note here:

1. The `enUS` translation is set to the boolean `true` instead of a string. This indicates the table key `"English text"` is to be used as the translation as well. This is in most cases only applicable to `enUS` locale, but in some cases the translation is the same as the source for some of the other western languages.
2. The `deDE` translation is set to the boolean `false` instead of a string. This indicates a missing translation.

### Usage of a translation

The translations are all loaded into one big table, and the code that uses them does so by calling the `l10n()` function with the English text as the only argument.

So any usage of the example defined above would be found in Questie's code as `l10n("English text")`. This also implies that changing a translation necessitates changing all usages of that translation.

### Finding and adding a missing translation

To find all missing translations for the a language you can do a search for `["llLL"] = false` across the `Questie/Localization/Translations` directory or the whole project, with `llLL` being the code for your language. Then replace the `false` with your translation. E.g. the diff for adding the German translation in the example above would look like this:

```diff
 ["English text"] = {
     ["ptBR"] = "Brazilian text",
     ["ruRU"] = "Russian text",
-    ["deDE"] = false,
+    ["deDE"] = "German text",
     ["koKR"] = "Korean text",
     ["esMX"] = "Mexican text",
     ["enUS"] = true,
     ["zhCN"] = "Chinese text",
     ["zhTW"] = "Taiwanese text",
     ["esES"] = "Spanish text",
     ["frFR"] = "French text",
 },
```

Note the `,` at the end of the line, it is needed.

### Changing an existing translation

When changing an existing translation you need to do the following things:

1. Change the English text in table header
2. Change all occurrences of the English text throughout the code
3. Change all the old translations or disable them

An example of the translation file changes might look like this:

```diff
-["English text"] = {
     ["ptBR"] = "Brazilian text",
     ["ruRU"] = "Russian text",
-    ["deDE"] = false,
+    ["deDE"] = "German text",
     ["koKR"] = "Korean text",
     ["esMX"] = "Mexican text",
     ["enUS"] = true,
     ["zhCN"] = "Chinese text",
     ["zhTW"] = "Taiwanese text",
     ["esES"] = "Spanish text",
     ["frFR"] = "French text",
 },