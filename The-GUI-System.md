The GUI system allows the user to make custom in game menus.\
This page has an example, all the GUI related functions are documented under the "GUI" part of the Lua documentation.
- - - -
### Example
```lua
-- Create an example menu
ExampleMenu = RCEngine.Menu()

-- Add some elements to the menu
ExampleMenu:AddElement(RCEngine.Hud.Text(200, 100, "This is a menu"))
ExampleMenu:AddElement(RCEngine.Hud.Image(0, 0, "darkbg.png")) -- darkbg.png is a background (menus don't have a background by default)

-- Create a button
local btn = RCEngine.Hud.Button(200, 127, 90, 25, "Click me")
-- Change it's on click event handler
btn:OnClick(function()
	RCEngine.OpenMenu("Main") -- Opens the main menu screen
end)

-- Add the button to the menu
ExampleMenu:AddElement(btn)

-- On game update
RCEngine.AddListener("Update", function(dt)
	if RCEngine.Actions.TEST then
		ExampleMenu:Open() -- Opens the menu
	elseif RCEngine.Actions.TEST2 then
		ExampleMenu:Close() -- Closes the menu
	end
end)
```