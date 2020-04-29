- - - -
To make the engine more moddable Lua has been added into the engine.\
To make scripts open the "**scripts**" folder and create a new Lua file. Any other file extensions won't be read by the engine!
- - - -
### Capturing Game Events

There's a function you will use all the time. It's attaching a listener for a game event.
```lua
RCEngine.AddListener("GameEvent", function)
```

Here's an example of capturing a game event:
```lua
-- The LevelStarted event passes in the map as a parameter
RCEngine.AddListener("LevelStarted", function(map)
    if map == "testingmap" then
        -- Clear player's inventory if the loaded map is 'testingmap'
        RCEngine.ClearInventory()
    end
end)
```
- - - -
**List of game events:**
- **LevelStarted**
  - **Parameters:** _string_ map
  - This event is called when the map loads.
- **EntityStateChanged**
  - **Parameters:** _entity_ entity, _string_ oldstate
  - This event is called when an entity changes state.
- **Update**
  - **Parameters:** _integer_ deltaTime
  - This event is called every frame of the game.
- - - -