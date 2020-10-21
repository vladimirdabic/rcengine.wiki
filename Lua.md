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
  - **Parameters:** _EntityInfo_ entity, _string_ oldstate
  - This event is called when an entity changes state.
- **Update**
  - **Parameters:** _integer_ deltaTime
  - This event is called every frame of the game.
- **WeaponStateChanged**
  - **Parameters:** _string_ oldstate, _string_ newstate
  - This event is called when the current weapon changes state.
- **TriggerEnter**
  - **Parameters:** _TriggerInfo_ trigger
  - This event is called when the player enters a trigger.
- - - -
### Lua Functions
This is a list of all functions you can call from Lua.
- - - -
**Inventory Functions:**
- **RCEngine.GiveWeapon("\<weapon\>")**
  - Give the specified weapon to the player.
- **RCEngine.SetWeapon("\<weapon\>")**
  - Set the player's current weapon to the specified weapon.\
Works even if the player doesn't have the weapon.
- **RCEngine.TakeWeapon("\<weapon\>")**
  - Take the specified weapon from the player if he has it.
- **RCEngine.ClearInventory()**
  - Clear the player's inventory.\
**Note**: Doesn't clear ammo.
- **RCEngine.PlayerHasWeapon("\<weapon\>")**
  - Returns **true** if the player has the specified weapon, otherwise it returns **false**.
- **RCEngine.GiveAmmo("\<ammo type\>", \<amount\>)**
  - Gives **amount** of **ammo type** to the player.
- - - -
\
**HUD Functions:**
- **RCEngine.SetCrosshair("\<graphic\>")**
  - Set the crosshair image to the specified graphic.\
The graphic must be in the folder **textures\hud**
- **RCEngine.Hud.DefaultHud(\<true/false\>)**
  - If given **false** it will hide the default hud, otherwise it will show the default hud.
- **RCEngine.Hud.Image(\<x\>, \<y\>, "\<graphic\>")**
  - Places a graphic on the HUD.\
The graphic must be in the folder **textures\hud**\
**Returns:** _HudImage_
- **RCEngine.Hud.Text(\<x\>, \<y\>, "\<text\>")**
  - Places text on the HUD.\
**Returns:** _HudText_
- **RCEngine.Hud.Button(\<x\>, \<y\>, \<width\>, \<height\>, \<button text\>)**
  - Places a button on the HUD.\
**Returns**: _HudButton_
- **RCEngine.Hud.SetViewportSize(\<width\>, \<height\>)**
  - Sets the viewport size to the specified size.\
Default viewport size: **853x480**
- **RCEngine.Hud.SetViewportPosition(\<x\>, \<y\>)**
  - Sets the viewport position to **x**, **y**\
Default viewport position: **0, 0**
- **RCEngine.Menu()**
  - Creates a menu instance that can hold and control HUD objects.\
**Returns**: _Menu_
- - - -
\
**Player Functions:**
- **RCEngine.SetHealth(\<number\>)**
  - Sets the player's health to the specified amount.
- **RCEngine.SetPosition(\<x\>, \<y\>, \<angle\>)**
  - Sets the player's position to **x**, **y** and sets the player's angle to **angle**
- **RCEngine.SetSpeed(\<number\>)**
  - Sets the player's speed to the specified amount.\
Default player speed is **1.5**. This might be different from game to game.
- **RCEngine.ForceAction("\<action\>")**
  - Forces an action in the engine.
- **RCEngine.PlaySound("\<sound\>", \<channel\>)**
  - Plays a sound on the specified channel.\
**Channel Range:** 1-32.
- **RCEngine.ActionIsDown("\<action\>") or RCEngine.Actions["\<action\>"]**
  - Returns **true** if the action is down, otherwise returns **false**.
- - - -
\
**Weapon Functions:**
- **RCEngine.SetWeaponState("\<state\>")**
  - Changes the current player's weapon state to the specified state.
- **RCEngine.GetWeaponStateInfo()**
  - **Returns:** _StateInfo_
- **RCEngine.FireBullet(\<x\>, \<y\>, \<angle\>, \<range\>)**
  - Fires a bullet from **x**, **y** towards **angle** with range **range**.\
The bullet does the same damage as the player's current weapon.\
**Default range:** 150.
- **RCEngine.GetWeaponInfo("\<weapon\>")**
  - **Returns:** _WeaponInfo_
- - - -
\
**Entity Functions:**
- **RCEngine.GetEntity(\<rcid\>)**
  - **Returns:** _Entity_\
The **rcid** can be a string referencing an entity with the ID of that string\
It can also be a number that the engine passes to you.\
The old name for this function was `GetEntityWorldInfo` this was changed in 1.5.0
- **RCEngine.GetAllEntities()**
  - **Returns:** _table_(_Entity_)
- - - -
\
**Level Functions:**
- **RCEngine.SpawnWeapon(\<x\>, \<y\>, "\<weapon\>", "\<graphic\>")**
  - Spawns a weapon at **x**, **y** with the specified graphic.\
The graphic must be in **textures\sprites**
- **RCEngine.SpawnAmmo(\<x\>, \<y\>, "\<weapon\>", "\<graphic\>", \<amount\>)**
  - Spawns ammo at **x**, **y** with the graphic **graphic**.\
The **amount** is how much ammo you get when picked up.\
The graphic must be in **textures\sprites**\
**Note**: You can't put an ammo type instead of the weapon, picking up ammo for that weapon will give you the ammo type the weapon uses.
- **RCEngine.SpawnObject(\<x\>, \<y\>, "\<graphic\>", \<true/false\>)**
  - Spawns an object at **x**, **y**.\
Last parameter determines if the object is solid or not.\
The graphic must be in **textures\sprites**
- **RCEngine.SpawnEntity(\<x\>, \<y\>, "\<entity\>")**
  - Spawns an entity at **x**, **y**.\
**Returns:** _EntityInfo_
- **RCEngine.RemoveObject(\<x\>, \<y\>)**
  - Deletes the object at **x**, **y**.
- **RCEngine.SetObjectTexture(\<x\>, \<y\>, "\<graphic\>")**
  - Changes the graphic for the object at **x**, **y**.
- **RCEngine.PlaceWall("\<wall type\>", \<x\>, \<y\>, "\<graphic\>", \<isdoor: true/false\>)**
  - Places a wall at **x**, **y**.\
**Note:** This hasn't been tested yet so it might not work.\
**Wall types:** horizontal, vertical, block.
- **RCEngine.RemoveWall("\<wall type\>", \<x\>, \<y\>)**
  - Places a wall at **x**, **y**.\
**Note:** This hasn't been tested yet so it might not work.\
**Wall types:** horizontal, vertical, block.
- **RCEngine.ChangeWallTexture("\<wall type\>", \<x\>, \<y\>, "\<graphic\>")**
  - Changes the wall texture at **x**, **y**.\
**Note:** This hasn't been tested yet so it might not work.\
**Wall types:** horizontal, vertical, block.
- - - -
\
**Other:**
- **RCEngine.OpenMenu("\<menu\>")**
  - Opens the specified menu.
- **RCEngine.LoadMap("\<map\>", \<save: true/false\>)**
  - Loads the specified map.\
If **save** is **true** then it will save player's data, if not it won't save anything.


