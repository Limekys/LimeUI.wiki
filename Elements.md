# Base info
All these elements have initial 5 optional arguments x, y, width, height and name which do not have to be specified. In case, if x and y of the element are not specified, it will be placed on the screen automatically depending on the context. If width and height are not specified, they will also be set automatically depending on the context, taking into account the default_min_width and default_min_height specified in the style. If you don't specify the name of the element, nothing bad will happen, but then you won't have access to the getElement function of the main LuiMain container for that element.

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
_Description:_

Just a text. By default, the text will be drawn within the size of the element, for example, if the text length is 500 pixels and the size of the element itself is 200, the right part of the text will be cut off and will be replaced by "...". But you can set the _scale_to_fit_ parameter to **true** when creating the element. Then all the text will fit, but it will be squashed into the element's frame or stretched if the height and width of the text is smaller than the element's frame.

_Syntax:_
```
LuiText([x], [y], [width], [height], [name], [text], [scale_to_fit]);
```

_Additional functions:_
* setTextHalign(halign) - Set horizontal aligment of text.
* setTextValign(valign) - Set vertical aligment of text.

_Example:_
```
text_main_menu = new LuiText(, , , , "textMainMenu", "Main menu", true);
text_options = new LuiText(, , , , "textOptions", "Options", true).setTextHalign(fa_center);
text_video = new LuiText(100, 200, 256, 32, "textVideo", "Video");
text_video.setTextHalign(fa_right).setTextValign(fa_bottom);
```

# LuiTextbox
A field for entering text.
