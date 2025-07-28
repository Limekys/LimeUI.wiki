#macro LIMEUI_VERSION "2025.07.27_ALPHA"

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
<img width="429" height="64" alt="2025_07_13_02_09_Runner_KlrtWHOUnI" src="https://github.com/user-attachments/assets/79a92553-1c62-4789-91fd-75a7aee8ff8a" />

_Description:_

It's just a button.

_Syntax:_
```
LuiButton([x], [y], [width], [height], [name], [text], [callback]);
```

_Functions:_
* setText(button_text) - Set button text.
* setColor(color) - Set custom button color.
* setIcon(sprite, scale) - Set icon sprite.

_Example:_
```
btn_exit = new LuiButton(, , , , "btnExit", "Exit game", function() { game_end() });
btn_exit.setColor(c_red).setIcon(sprExitIcon);
```

# LuiCheckbox
<img width="148" height="60" alt="2025_07_13_02_10_Runner_fYW3VGp3yv" src="https://github.com/user-attachments/assets/9f54d000-b650-4d3a-8f35-d04c47a9875b" />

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
<img width="314" height="202" alt="2025_07_13_02_11_Runner_jZGiyfBKre" src="https://github.com/user-attachments/assets/15bffe75-c2f9-4cfe-b912-5575fe63dfe5" />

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
<img width="285" height="280" alt="2025_07_13_02_13_Runner_SWZ0SDSmiI" src="https://github.com/user-attachments/assets/52a76103-3706-4245-bd4a-111cdd6bcda5" />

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
<img width="371" height="53" alt="2025_07_13_02_14_Runner_fdpdyWuNTf" src="https://github.com/user-attachments/assets/c93fbc7b-84c6-4b12-b248-b11146bd7da9" />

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
<img width="129" height="118" alt="2025_07_13_02_14_Runner_Qy6MhgdJwN" src="https://github.com/user-attachments/assets/da523f8b-d31c-447d-b8a2-593acfa0e903" />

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
<img width="276" height="243" alt="2025_07_13_02_15_Runner_S9cdODClu4" src="https://github.com/user-attachments/assets/d1a6966d-44c1-44df-b082-db8e8d872bc7" />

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
<img width="302" height="56" alt="2025_07_13_02_15_Runner_cmECE0jwQJ" src="https://github.com/user-attachments/assets/5f837730-b2d1-4cea-873d-50a99ce4973f" />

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
<img width="544" height="297" alt="2025_07_13_02_16_Runner_apzgMuCHF3" src="https://github.com/user-attachments/assets/ff160a85-8467-47c4-aebe-3fb5b492bff1" />

_Description:_

This item displays the specified sprite with certain settings.

_Syntax:_
```
LuiImage([x], [y], [width], [height], [name], [sprite], [subimg], [color], [alpha], [maintain_aspect]);
```

_Functions:_
* setSprite(sprite) - Set sprite
* setSubimg(subimg) - Set subimg of sprite
* setColor(color) - Set blend color for sprite
* setAlpha(_alpha) - Set alpha for sprite
* setMaintainAspect(_maintain_aspect) - Set maintain aspect of sprite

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
* setSprite(sprite) - Set sprite
* setSubimg(subimg) - Set subimg of sprite
* setColor(color) - Set blend color for sprite
* setAlpha(_alpha) - Set alpha for sprite
* setMaintainAspect(_maintain_aspect) - Set maintain aspect of sprite

_Example:_
```
sprite_youtube = new LuiImageButton(, , , 64, , sYoutube_64px, , , , , function() {
    url_open("https://www.youtube.com/@Limekys")
});
```

# LuiTabs
<img width="568" height="365" alt="image" src="https://github.com/user-attachments/assets/045ad238-4b66-4727-9177-a906d5d9e790" />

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
<img width="161" height="74" alt="image" src="https://github.com/user-attachments/assets/8eef3313-05b9-4260-a82c-47c481281385" />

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
<img width="126" height="42" alt="image" src="https://github.com/user-attachments/assets/4d0519ac-7912-4875-81f0-d86daad69a2e" />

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
<img width="453" height="104" alt="image" src="https://github.com/user-attachments/assets/d81c1fce-d641-4e4b-ae06-126224052602" />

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
<img width="205" height="57" alt="image" src="https://github.com/user-attachments/assets/fa91e7a7-e3cc-4e5d-ba5f-056d30d1aa50" />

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
<img width="207" height="58" alt="image" src="https://github.com/user-attachments/assets/d5834bf4-881a-4ac6-aa69-229be750c377" />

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
<img width="315" height="345" alt="image" src="https://github.com/user-attachments/assets/f0bd51c4-9ce0-4d7a-a07e-e48843e491a2" />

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
