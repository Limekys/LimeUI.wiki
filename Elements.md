# LuiMain
This is main UI container wich would be controll and render your UI.

# LuiBase
The basic constructor of all elements, which contains all the basic functions and logic of each element.

# LuiBlockArea
Black transparent area. Use to darken an area or the whole screen, e.g. for a pop-up message. //???//ссылка на LuiMessage//???//

# LuiButton
It's just a button.

_Example:_
```
btn_exit = new LuiButton(, , , , "btnExit", "Exit game", function() { game_end() });
```

# LuiCheckbox
A button with a boolean value, either marked or unmarked.

# LuiContainer
An empty, invisible container for elements.

# LuiDropDown
Drop-down list.

# LuiDropDownItem
An element for a drop-down list.

# LuiPanel
A visually visible container for placing elements in it.

_Example:_
```
panel_menu = new LuiPanel( , , , , "panelMainMenu");
```

# LuiProgressBar
A progress bar/loading/filling anything.

# LuiScrollPanel
Visually visible panel, but with the ability to scroll down/up.

# LuiSlider
Slider with a limited value from and to, e.g. to change the volume.

# LuiSprite
Just a sprite.

# LuiSpriteButton
A sprite that is a button.

# LuiTabGroup
Tabbed panel.

# LuiTab
Tab, used for LuiTabGroup. //???//ссылка на LuiTabGroup//???//

# LuiText
Just a text.

_Example:_
```
text_main_menu = new LuiText(, , , , "textMainMenu", "Main menu", true);
```

# LuiTextbox
A field for entering text.
