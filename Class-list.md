- - - -
This is a list of Lua classes defined for RCEngine\
These are all case-sensitive!
- - - -
### WeaponInfo
- **name**
  - Weapon's name.
- **damage**
  - How much damage it deals.
- **ammo_give**
  - How much ammo it gives.
- **ammo_take**
  - How much ammo it takes when firing.
- **ammo_type**
  - What ammo type it uses. 
- **slot**
  - What slot it's in.
- **ammo**
  - How much ammo it currently has.
- - - -
### Entity
- **name**
  - Entity's name.
- **health**
  - Entity's health.
- **x**
  - Entity's X position.
- **y**
  - Entity's Y position.
- **alert**
  - Current alert value, used by the engine, cannot be modified.
- **playervisible**
  - **0** - Entity cannot see the player.\
**1** - Entity can see the player.
- **rcid**
  - Entity's RCEngine ID, this cannot be modified.
- **id**
  - Entity's ID, the ID can be changed from the level editor.
- **state**
  - Entity's current state.
- **angle**
  - Entity's current facing angle.
- **animationframe**
  - Current frame of the state.
- **Remove()**
  - Removes the entity from the level.
- **SetState("State Name")**
  - Changes the entity state.
- **SetDirection(dir)**
  - Direction must be a number from 0 to 31.
- **SetAngle(angle)**
  - This gets rounded down to 0-31 so there's no point in using it.
- **SetPosition(x, y)**
  - Changes the position of the entity.\
    The X, Y coorinates are in tiles.
- **LookAt(x, y)**
  - Makes the entity look towards the coordinates.
- - - -
### StateInfo
Currently, this is only used by weapons.
- **name**
  - State name.
- **frame**
  - Current Letter (frame).
- **tick**
  - How much ticks is left until next frame.
- **line**
  - Current line in the state.
- - - -
### HudImage
- **id**
  - Image's RCEngine ID, cannot be changed.
- **Image**
  - Current displayed graphic.
- **x**
  - X position on the HUD.
- **y**
  - Y position on the HUD.
- **SetImage("\<graphic\>")**
  - Changes the currently displayed graphic to the specified graphic.\
The graphic must be in **textures\hud**
- **Destroy()**
  - Gets rid of the image from the HUD.
- **SetPosition(\<x\>, \<y\>)**
  - Changes the position of the image to **x**, **y**.\
Top-Left is 0, 0
- - - -
### HudText
- **id**
  - Text's RCEngine ID, cannot be changed.
- **Text**
  - Current displayed text.
- **font**
  - Text Font.
- **x**
  - X position on the HUD.
- **y**
  - Y position on the HUD.
- **SetText("\<text\>")**
  - Changes the currently displayed text to the specified text.
- **Destroy()**
  - Gets rid of the text from the HUD.
- **SetPosition(\<x\>, \<y\>)**
  - Changes the position of the text to **x**, **y**.\
Top-Left is 0, 0
- **SetFont("\<font name\>")**
  - Changes the current font to the specified one.
- **SetFontSize(\<size\>)**
  - Changes the font size to the specified size.
- **SetColor(\<red\>, \<green\>, \<blue\>)**
  - Changes the text's color.
- - - -
### HudButton
- **id**
  - Button's RCEngine ID, cannot be changed.
- **Text**
  - A reference to a _HudText_ object.\
The button uses a HudText object for displaying the button text.
- **x**
  - X position on the HUD.
- **y**
  - Y position on the HUD.
- **Destroy()**
  - Gets rid of the button from the HUD.
- **SetPosition(\<x\>, \<y\>)**
  - Changes the position of the button to **x**, **y**.\
Top-Left is 0, 0
- **SetColor(\<red\>, \<green\>, \<blue\>)**
  - Changes the button's background color.
- **SetImage(\<graphic\>)**
  - Changes the button's background to an image.\
The graphic must be in the folder **textures\hud**
- **MouseIsOver()**
  - Returns **true** if the mouse pointer is over the button otherwise it returns **false**.
- **OnClick(\<function\>)**
  - Assigns a function to the button's on click handler.
- - - -
### Menu
- **open**
  - Is the menu open? (true/false).
- **elements**
  - Table that holds all of the menu's elements.
- **Open()**
  - Opens the menu.
- **Close()**
  - Closes the menu.
- **AddElement(\<_HudElement_\>)**
  - Adds a hud element to the menu.
- **OnOpen(\<function\>)**
  - Assigns a function to the menu's on open handler.
- **OnClose(\<function\>)**
  - Assigns a function to the menu's on close handler.
- - - -
### TriggerInfo
- **action**
  - The trigger action. This is specified from the editor.
- **args**
  - The trigger arguments. This is specified from the editor.
- **multiple**
  - **0** - The trigger can be triggered only once.\
**1** - The trigger can be triggered multiple times.
- **id**
  - _This is optional_\
The trigger's ID. This is specified from the editor.
- - - -
