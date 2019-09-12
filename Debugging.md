For debugging purpose you can trick Questie to think your character is something else. You can add the following lines of code on top of the `Questie.lua`:

**Change character level**
```lua
UnitLevel = function() return 10; end
```

**Change character class**
```lua
UnitClass = function() return "hunter", "hunter"; end
```

**Change character race**
```lua
UnitRace = function() return "nightelf", "nightelf"; end
```
