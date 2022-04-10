# Module system

The module loading system was introduced so our code doesn't pollute the global addon namespace. Sadly this means some boilerplate code is required to use Questie functions from the console or other addons.

## Usage from the console

### Debug setting

You can enable Questie debug mode in the settings, this should enable you to simply call Questie functions on the console, e.g.:

`/dump QuestieDB:GetNPC(123)`

### Prefix

You can prefix the functions you want to access with the loader function, although this might get a bit long if you want to chain things:

`QuestieLoader:ImportModule("QuestieDB"):GetNPC(123)`

## Usage from another addon

We are not generally opposed to other addons using our code for their purposes, it is obvious why parts of it could be interesting. Especially the DB, which coincidentally should be a relatively safe module to access externally as well.

Which brings me to restrictions. Our main interest is keeping Questie working fine, so if we see functionality broken or abused by other addons, we might remove or change it without prior warning. So when using modules from Questie please watch out that they are not used in a way that interferes. In particular, please leave our `SavedVariables` and the `QuestieOptions`-module alone without having asked for permission, or do read-only access.

**When in doubt, please create an [issue](https://github.com/Questie/Questie/issues/new/choose) or come find us on [Discord](https://discord.gg/s33MAYKeZd).**

That being said, we will try to keep our interfaces as stable as we can, but changes might become necessary. Where needed we could add API-like interfaces, please send an issue or a PR if you have an idea.

### Single use

If you want to call a Questie function just once you can basically do it like explained in the "Prefix"-method above, although it might be preferable to use the "Repeated use"-method below anyway, especially when the call is inside a function that might be called repeatedly.

`QuestieLoader:ImportModule("QuestieDB"):GetNPC(123)`

### Repeated use

The best way to use Questie modules repeatedly is to load the module into the local namespace in every file you need it, like we do on top of most of our files ourselves.

`local QuestieDB = QuestieLoader:ImportModule("QuestieDB")`

The `local` is quite important here, so the `QuestieDB` that is created is not in the global namespace, which might lead to all kind of weird side-effects, so please be careful. Doing it like this allows access throughout the whole file (below the import) as well as inside functions:

```lua
-- always make sure to use local variables for the results when calling QuestieLoader, so the global namespace isn't polluted
local QuestieDB = QuestieLoader:ImportModule("QuestieDB")
local ZoneDB = QuestieLoader:ImportModule("ZoneDB")

-- load something from Questie into a local variable that's available in the files namespace
local zoneMap = ZoneDB:GetZonesWithQuests()

function yourFunction1() {
    -- load something from Questie into a local variable that's available in the functions namespace
    local npc = QuestieDB:GetNPC(123)
    -- use variable from file namespace
    doSomething(zoneMap)
}

function yourFunction2() {
    -- the npc earlier was just made available inside its function, not the whole file, so here we have to create it again
    local npc = QuestieDB:GetNPC(123)
}
```
