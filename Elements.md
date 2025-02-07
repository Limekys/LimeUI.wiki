All these elements have initial 5 optional arguments x, y, width, height and name which do not have to be specified. In case, if x and y of the element are not specified, it will be placed on the screen automatically depending on the context. If width and height are not specified, they will also be set automatically depending on the context, taking into account the default_min_width and default_min_height specified in the style. If you don't specify the name of the element, nothing bad will happen, but then you won't have access to the getElement function of the main LuiMain container for that element.

# LuiMain
_Description:_

Main UI container wich would be controll and render your UI.

_Syntax:_
```
LuiMain();
```

_Functions:_
* update() - All logic of UI (Should be placed in step event)
* render() - Draw UI
* getElement(name) - Get element by its name

_Example:_
```
game_ui = new LuiMain().setStyle(demo2_style);
```

# LuiBase
_Description:_

The basic constructor of all elements, which contains all the basic functions and logic of each element.

_Syntax:_
```
LuiBase();
```

_Functions:_

Getters:

* get() - Get value of this element
* getStyle() - Returns style struct of an element
* getFirst() - Get first element in content array
* getLast() - Get last element in content array
* getContainer() - Get container element
* getTopmostElement() - Returns topmost element on UI

Setters:

* set(value) - Set value of this element.
* setName(string) - Set element unique identificator name (Used for get element from main ui container via getElement())
* setTooltip(string) - Set popup text to element when mouse on it.
* setBinding(_source, _variable) - Binds the object/struct variable to the element value.
* setFocus() - Set focus on an element.
* setStyle(style) - Set style
* setStyleChilds(style) - Set style for child elements
* setCallback(callback_function) - Set callback function
* setNeedToUpdateContent(update_parent) - Set flag to update content
* setVisible(visible) - Set element visibility
* setVisibilitySwitching(_allow) - Enable or disable visibility switching by function setVisible()
* setRenderRegionOffset(_region) - Set offset region for render content
* setMouseIgnore(_ignore) - Enables/Disables mouse ignore mode

System:

* removeFocus() - Remove focus from element.
* activate() - Activate an element.
* deactivate() - Deactivate an element.
* addContent(elements) - Add elements in this element.
* isInteracting() - Checks if there is any interaction with UI at the moment using mouse or keyboard.
* isInteractingMouse() - Checks if there is any interaction with UI at the moment using mouse.
* isInteractingKeyboard() - Checks if there is any interaction with UI at the moment using keyboard.
* update() - The logic for updating an element and its children.
* render() - Drawing of an element and its children.
* renderDebug() - Drawing debug info of an element and its children.
* destroy() - Destroy an element.
* destroyContent() - Destroy childrens elements of an element.

_Example:_
```
base_element = new LuiBase();
```

# LuiBlockArea
_Description:_

Black transparent area. Use to darken an area or the whole screen, e.g. for a pop-up message. Now used in [showLuiMessage](https://github.com/Limekys/LimeUI/wiki/Functions#showluimessage)

_Syntax:_
```
LuiBlockArea([x], [y], [width], [height], [name]);
```

_Functions:_
* setColor(color) - Set color for block area (default is c_black).
* setAlpha(alpha) - Set alpha for block area (default is 0.5).

_Example:_
```
var _block_area = new LuiBlockArea(0, 0, display_get_gui_width(), display_get_gui_height(), "block_area");
_block_area.setColor(c_red).setAlpha(0.25);
```

# LuiButton
_Description:_

It's just a button.

_Syntax:_
```
LuiButton([x], [y], [width], [height], [name], [text], [callback]);
```

_Functions:_
* setColor(color) - Set custom button color.
* setIcon(sprite, scale) - Set icon sprite.

_Example:_
```
btn_exit = new LuiButton(, , , , "btnExit", "Exit game", function() { game_end() });
btn_exit.setColor(c_red).setIcon(sprExitIcon);
```

# LuiCheckbox
_Description:_

A button with a boolean value, either marked or unmarked.

_Syntax:_
```
LuiCheckbox([x], [y], [width], [height], [name], [value], [callback]);
```

_Functions:_
* setPinMargin(value) - Set pin margin in checkbox. //???//Add here screenshot with description//???//

_Example:_
```
checkbox_fullscreen = new LuiCheckbox(, , 48, 48, "checkboxFullscreen", false);
```

# LuiContainer
_Description:_

An empty, invisible container for elements.

_Syntax:_
```
LuiContainer([x], [y], [width], [height], [name]);
```

_Functions:_
* none

_Example:_
```
menu_container = new LuiContainer();
```

# LuiDropDown
_Description:_

Drop-down list.

_Syntax:_
```
LuiDropDown([x], [y], [width], [height], [name], [hint], [callback]);
```

_Functions:_
* addItems(items) - Add [LuiDropDownItem](https://github.com/Limekys/LimeUI/wiki/Elements#luidropdownitem)'s

_Example:_
```
dropdown_menu = new LuiDropDown( , , , , , "Select theme...").set("Dark").setTooltip("Change UI theme");
```

# LuiDropDownItem
_Description:_

An element for a drop-down list. Used for [LuiDropDown](https://github.com/Limekys/LimeUI/wiki/Elements#luidropdown) _**This element doesn't have the usual five arguments at the beginning like the other elements!**_

_Syntax:_
```
LuiDropDownItem([name], [text], [callback])
```

_Functions:_
* none

_Example:_
```
drop_item1 = new LuiDropDownItem( , "Dark", function() {
	with(oDemo) { my_ui.setStyle(demo_style_dark) }
});
drop_item2 = new LuiDropDownItem( , "Light", function() {
	with(oDemo) { my_ui.setStyle(demo_style_light) }
});
drop_item3 = new LuiDropDownItem( , "Modern", function() { 
	with(oDemo) { my_ui.setStyle(demo_style_modern) }
});
dropdown_menu.addItems([drop_item1, drop_item2, drop_item3]);
```

# LuiPanel
_Description:_

A visually visible container for placing elements in it.

_Syntax:_
```
LuiPanel([x], [y], [width], [height], [name]);
```

_Functions:_
* none

_Example:_
```
panel_menu = new LuiPanel( , , , , "panelMainMenu");
```

# LuiProgressBar
_Description:_

A progress bar/loading/filling anything.

_Syntax:_
```
LuiProgressBar([x], [y], [width], [height], [name], [value_min], [value_max], [show_value], [value], [rounding]);
```

_Functions:_
* setRounding(value) - Sets the rounding rule for the value (0 - no rounding, 0.1 - round to tenths...).

_Example:_
```
demo_loading = new LuiProgressBar( , , , , , 0, 100, true, 0, 1);
```

# LuiScrollPanel
_Description:_

Visually visible panel, but with the ability to scroll down/up content.

_Syntax:_
```
LuiScrollPanel([x], [y], [width], [height], [name]);
```

_Functions:_
* setSurfaceOffset(array:[left,right,top,bottom]) - Set surface offset.
* cleanScrollPanel() - Clean surface panel from elements.
* rearrangeElements() - Rearrange all elements in scroll panel.

_Example:_
```
scroll_panel = new LuiScrollPanel();
```

# LuiSlider
_Description:_

Slider with a limited value from and to, e.g. to change the volume.

_Syntax:_
```
LuiSlider([x], [y], [width], [height], [name], [value_min], [value_max], [value], [rounding], [callback]);
```

_Functions:_
* setRounding(value) - Sets the rounding rule for the value (0 - no rounding, 0.1 - round to tenths...).

_Example:_
```
slider_music = new LuiSlider(, , , , "sliderMusic", 0, 100, 75, 1);
```

# LuiSprite
_Description:_

This item displays the specified sprite with certain settings.

_Syntax:_
```
LuiSprite([x], [y], [width], [height], [name], [sprite], [subimg], [color], [alpha], [maintain_aspect]);
```

_Functions:_
* setSprite(sprite) - Set sprite.
* setColor(color) - Set blend color for sprite.

_Example:_
```
sprite_car_1 = new LuiSprite( , , , 256, , sCar);
sprite_car_2 = new LuiSprite( , , , 256, , sCar, , , , false);
sprite_car_3 = new LuiSprite( , , , 256, , sCarFlip);
sprite_car_4 = new LuiSprite( , , , 256, , sCarFlip, , , , false);
```

# LuiSpriteButton
_Description:_

This item displays the specified sprite with certain settings but works like a button.

_Syntax:_
```
LuiSpriteButton([x], [y], [width], [height], [name], [sprite], [subimg], [color], [alpha], [maintain_aspect], [callback]);
```

_Functions:_
* setSprite(sprite) - Set sprite.
* setColor(color) - Set blend color for sprite.

_Example:_
```
sprite_youtube = new LuiSpriteButton(, , , 64, , sYoutube_64px, , , , , function() {
    url_open("https://www.youtube.com/@Limekys")
});
```

# LuiTabGroup
_Description:_

Panel with tabs.

_Syntax:_
```
LuiTabGroup([x], [y], [width], [height], [name], [tab_height]);
```

_Functions:_
* addTabs(tabs) - Add [LuiTab](https://github.com/Limekys/LimeUI/wiki/Elements#luitab)'s.
* tabDeactivateAll() - Deactivate all tabs.

_Example:_
```
tab_group = new LuiTabGroup( , , 550, 332, "LuiTabGroup", 46);
```

# LuiTab
_Description:_

Tab, used for [LuiTabGroup](https://github.com/Limekys/LimeUI/wiki/Elements#luitabgroup). _**This element doesn't have the usual five arguments at the beginning like the other elements!**_

_Syntax:_
```
LuiTab([name], [text]);
```

_Functions:_
* tabActivate() - Activate current tab.
* tabDeactivate() - Deactivate current tab.
* addContent(elements) - Works like usual addContent, but redirect add content to tab_container of this tab.

_Example:_
```
//Create tabs for tabGroup
tab_panels = new LuiTab("tabPanels", "Panels").setIcon(sIconMenu);
tab_search = new LuiTab("tabSearch", "Search").setIcon(sIconSearch);
tab_sprites = new LuiTab("tabSprites", "Sprites").setIcon(sIconPalette);
tab_about = new LuiTab("tabAbout", "About").setIcon(sIconInfo);
//Add tabs to tabgroup
tab_group.addTabs([tab_panels, tab_search, tab_sprites, tab_about]);
```

# LuiText
_Description:_

Just a text. By default, the text will be drawn within the size of the element, for example, if the text length is 500 pixels and the size of the element itself is 200, the right part of the text will be cut off and will be replaced by "...". But you can set the _scale_to_fit_ parameter to **true** when creating the element. Then all the text will fit, but it will be squashed into the element's frame or stretched if the height and width of the text is smaller than the element's frame.

_Syntax:_
```
LuiText([x], [y], [width], [height], [name], [text], [scale_to_fit]);
```

_Functions:_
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
_Description:_

A field for entering text.

_Syntax:_
```
LuiTextbox([x], [y], [width], [height], [name], [start_text], [hint], [is_password], [max_length], [callback]);
```

_Functions:_
* none

_Example:_
```
new LuiTextbox( , , , , , , "login", false, , function () {
    oDemo.demo_login = get();
});
new LuiTextbox( , , , , , , "password", true, 32).setBinding(oDemo, "demo_password");
```
