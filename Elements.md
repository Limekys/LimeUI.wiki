All these elements have initial 5 optional arguments x, y, width, height and name which do not have to be specified. In case, if x and y of the element are not specified, it will be placed on the screen automatically depending on the context. If width and height are not specified, they will also be set automatically depending on the context, taking into account the min_width and min_height specified in the style. If you don't specify the name of the element, nothing bad will happen, but then you won't have access to this element by getElement function of the main LuiMain container.

# LuiBase
_Description:_

The basic constructor of all elements, which contains all the basic functions and logic of each element.

_Functions:_

[All element methods](https://github.com/Limekys/LimeUI/wiki/Element-methods)

# LuiMain
_Description:_

Main UI container wich would be controll and render your UI.

_Syntax:_
```
LuiMain();
```

_Functions:_

[All main ui methods](https://github.com/Limekys/LimeUI/wiki/Main-UI-methods)

_Example:_
```
game_ui = new LuiMain().setStyle(demo2_style);
```

# LuiBox
_Description:_

Colored and may be transparent rectangle area. Use to colored an area or the whole screen, e.g. for a pop-up message. Now used in [luiShowMessage](https://github.com/Limekys/LimeUI/wiki/Functions#luiShowMessage)

_Syntax:_
```
LuiBox([x], [y], [width], [height], [name]);
```

_Functions:_
* setColor(color) - Set color for block area (default is c_black).
* setAlpha(alpha) - Set alpha for block area (default is 0.5).

_Example:_
```
var _block_area = new LuiBox(0, 0, display_get_gui_width(), display_get_gui_height(), "block_area");
_block_area.setColor(c_red).setAlpha(0.25);
_block_area.setPositionType(flexpanel_position_type.absolute);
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
* setText(_text) - Set display text (render right of element).

_Example:_
```
checkbox_fullscreen = new LuiCheckbox(, , 48, 48, "checkboxFullscreen", false);
```

# LuiContainer
_Description:_

An empty, invisible container for elements **with padding on the sides** for elements with **column** stacking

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

# LuiRow
_Description:_

An empty, invisible container with **no padding on the sides** for elements with **row** stacking

_Syntax:_
```
LuiRow([x], [y], [width], [height], [name]);
```

_Functions:_
* none

_Example:_
```
new LuiRow().addContent([
    checkbox_element, text_element
]),
```

# LuiColumn
_Description:_

An empty, invisible container with **no padding on the sides** for elements with **column** stacking

_Syntax:_
```
LuiColumn([x], [y], [width], [height], [name]);
```

_Functions:_
* none

_Example:_
```
new LuiColumn().addContent([
    first_element,
    second_element
]),
```

# LuiAbsoluteContainer
_Description:_

An empty, invisible container **with absolute position** on the screen for elements

_Syntax:_
```
LuiAbsoluteContainer([x], [y], [width], [height], [name]);
```

_Functions:_
* none

_Example:_
```
new LuiAbsoluteContainer().addContent([
    first_element,
    second_element
]),
```

# LuiComboBox
_Description:_

Drop-down list.

_Syntax:_
```
LuiComboBox([x], [y], [width], [height], [name], [hint], [callback]);
```

_Functions:_
* addItems(items) - Add [LuiComboBoxItem](https://github.com/Limekys/LimeUI/wiki/Elements#LuiComboBoxitem)'s

_Example:_
```
dropdown_menu = new LuiComboBox( , , , , , "Select theme...").set("Dark").setTooltip("Change UI theme");
```

# LuiComboBoxItem
_Description:_

An element for a drop-down list. Used for [LuiComboBox](https://github.com/Limekys/LimeUI/wiki/Elements#LuiComboBox) _**This element doesn't have the usual five arguments at the beginning like the other elements!**_

_Syntax:_
```
LuiComboBoxItem([name], [text], [callback])
```

_Functions:_
* none

_Example:_
```
drop_item1 = new LuiComboBoxItem( , "Dark", function() {
	with(oDemo) { my_ui.setStyle(demo_style_dark) }
});
drop_item2 = new LuiComboBoxItem( , "Light", function() {
	with(oDemo) { my_ui.setStyle(demo_style_light) }
});
drop_item3 = new LuiComboBoxItem( , "Modern", function() { 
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

A progress bar for display loading/filling anything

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

# LuiProgressRing
_Description:_

A progress ring for display loading/filling anything

_Syntax:_
```
LuiProgressRing([x], [y], [width], [height], [name], [value_min], [value_max], [show_value], [value], [rounding]);
```

_Functions:_
* setRounding(value) - Sets the rounding rule for the value (0 - no rounding, 0.1 - round to tenths...).

_Example:_
```
demo_loading = new LuiProgressRing( , , , , , 0, 100, true, 65, 1);
```

# LuiScrollPanel
_Description:_

Visually visible panel, but with the ability to scroll down/up content.

_Syntax:_
```
LuiScrollPanel([x], [y], [width], [height], [name]);
```

_Functions:_
* cleanScrollPanel() - Clean surface panel from elements.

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

# LuiImage
_Description:_

This item displays the specified sprite with certain settings.

_Syntax:_
```
LuiImage([x], [y], [width], [height], [name], [sprite], [subimg], [color], [alpha], [maintain_aspect]);
```

_Functions:_
* setSprite(sprite) - Set sprite.
* setColor(color) - Set blend color for sprite.

_Example:_
```
sprite_car_1 = new LuiImage( , , , 256, , sCar);
sprite_car_2 = new LuiImage( , , , 256, , sCar, , , , false);
sprite_car_3 = new LuiImage( , , , 256, , sCarFlip);
sprite_car_4 = new LuiImage( , , , 256, , sCarFlip, , , , false);
```

# LuiImageButton
_Description:_

This item displays the specified sprite with certain settings but works like a button.

_Syntax:_
```
LuiImageButton([x], [y], [width], [height], [name], [sprite], [subimg], [color], [alpha], [maintain_aspect], [callback]);
```

_Functions:_
* setSprite(sprite) - Set sprite.
* setColor(color) - Set blend color for sprite.

_Example:_
```
sprite_youtube = new LuiImageButton(, , , 64, , sYoutube_64px, , , , , function() {
    url_open("https://www.youtube.com/@Limekys")
});
```

# LuiTabs
_Description:_

Panel with tabs.

_Syntax:_
```
LuiTabs([x], [y], [width], [height], [name], [tab_height]);
```

_Functions:_
* addTabs(tabs) - Add [LuiTab](https://github.com/Limekys/LimeUI/wiki/Elements#luitab)'s.
* tabDeactivateAll() - Deactivate all tabs.

_Example:_
```
tab_group = new LuiTabs( , , 550, 332, "LuiTabs", 46);
```

# LuiTab
_Description:_

Tab, used for [LuiTabs](https://github.com/Limekys/LimeUI/wiki/Elements#LuiTabs). _**This element doesn't have the usual five arguments at the beginning like the other elements!**_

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

# LuiInput
_Description:_

A field for entering text.

_Syntax:_
```
LuiInput([x], [y], [width], [height], [name], [start_text], [hint], [is_password], [max_length], [callback]);
```

_Functions:_
* none

_Example:_
```
new LuiInput( , , , , , , "login", false, , function () {
    oDemo.demo_login = get();
});
new LuiInput( , , , , , , "password", true, 32).setBinding(oDemo, "demo_password");
```

# LuiToggleButton
_Description:_

Works like checkbox or switch, lights with accent color when value true.

_Syntax:_
```
LuiToggleButton([x], [y], [width], [height], [name], [value], [text], [callback]);
```

_Functions:_
* setColor(color) - Set custom button color.
* setIcon(sprite, scale) - Set icon sprite.

_Example:_
```
new LuiToggleButton(, , , , , , "ToggleButton");
```

# LuiToggleSwitch
<img width="207" height="63" alt="2025_07_13_02_08_Runner_bHRZNdPkih" src="https://github.com/user-attachments/assets/c05db3cb-6f67-49fb-bc52-8859dc05aeac" />

_Description:_

A switch in the form of a small slider that can be in the on and off position.

_Syntax:_
```
LuiToggleSwitch([x], [y], [width], [height], [name], [value], [text], [callback]);
```

_Functions:_
* setText(_text) - Set display text (render right of element).

_Example:_
```
new LuiToggleSwitch(, , 64).setBinding(oDemo, "demo_loading_state")
```

# LuiWindow
_Description:_

A draggable window with a header, similar to Windows windows.

_Syntax:_
```
LuiWindow([x], [y], [width], [height], [name], [title]);
```

_Functions:_
* none

_Example:_
```
new LuiWindow(100, 500, 300, 300, , "Secret database").centerContent().addContent([
	new LuiImage(, , 64, 64, , sIconKey),
	new LuiRow().addContent([
		new LuiInput(, , , , , "", "login")
	]),
	new LuiRow().addContent([
		new LuiInput(, , , , , "", "password", true)
	]),
	new LuiButton(, , 150, 32, , "Login", function() {
		luiShowMessage(oDemo.my_ui, , , "Wrong password!", "OK!");
	})
])
```
