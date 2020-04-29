To edit menus for your game you can open the **menu.rcdef** file.\
You must have a menu called "Main" since that is the first menu that will be loaded when opening your game!

This is the basic syntax:
```
BlockType "BlockName"
{
  Key Value
  Key Value1, Value2
}
```

The main block types are the following:
* **ListMenu** - A list of commands, such as the main menu.
* **OptionValue** - A way to pair meaningful names to values.


### ListMenu Instructions
An instruction changes how the next elements will be treated.

* **Font "\<font name\>" [, "\<font color\>" ]**
  - Chooses which font will be used from then on.
* **Position \<x\>, \<y\>**
  - Forcibly changes the starting position for the next element. (The position of the each element is normally automatically calculated from the position of the last element.)
* **Selector "\<graphic\>", \<x\>, \<y\>**
  - Changes the graphic used to indicate the currently selected menu item in a ListMenu. The coordinates provided are offsets from the current menu item.
* **StaticText "\<text\>" [, "\<fcolor\>"]**
  - Displays non-interactive text.
* **StaticCenteredText "\<text\>" [, "\<fcolor\>"]**
  - Displays non-interactive text that's centered horizontally.
* **Control "\<label\>", "\<action\>"**
  - For changing key bindings.
* **Option "\<label\>", "\<EVAR\>", "\<OptionValue reference\>"**
  - Allows you to set an engine variable to different values, using an OptionValue block as a reference to give names to these values. "OnOff" will work for a default two switch toggle without having to make a new definition.
* **Slider "\<label\>", "\<EVAR\>", \<minimum\>, \<maximum\>, \<inc\>**
  - Allows you to set an engine variable to a range of values between <min> and <max>, using steps of <inc> units.
* **Command "\<label\>", "\<command\>"**
  - Calls an engine command. For the list of engine commands scroll down.
* **TextItem "\<label\>", "\<menu block reference\>"**
  - "label" assigns a textual selector to open "menu block reference" menu
* **Submenu "\<label\>", "\<menu block reference\>"**
  - Same as TextItem
* **Background "\<graphic\>", "\<music\>"**
  - Sets the background image and plays the specified music.\
Putting "**-**" as the graphic will set the background to black.\
Putting "**--**" as the graphic will keep the last background image.
* **ClickSound "\<sound\>"**
  - This changes the sound that plays when you click on an item in the menu.\
Putting " " will clear the sound.

### Engine Commands
* **quit**
  - Quits the engine.
* **new \<map\>**
  - Starts a new game and loads the specified map (Any previous saves will be deleted).
* **continue**
  - Continues the game from the last save.
* **map \<map\>**
  - Starts a map without loading the last save.

### Examples
This example defines a new menu with a slider to change the volume and a option to change fullscreen mode with a optionvalue.
```
ListMenu "My Settings"
{
  Slider "Volume", "volume", 0, 100, 1
  Option "Fullscreen", "fullscreen", "NewOnOff"
}

OptionValue "NewOnOff"
{
  false, "It's off :("
  true, "It's on!"
}
```