> LIMEUI_VERSION "2025.08.16"

# Constructor

Styles set the overall look of the entire UI. The LuiStyles constructor contains variables for sprites, colors, sounds, fonts and other settings. Styles must be set before creating your UI, otherwise none of the elements will be visible, as almost every value is undefined by default. You can also create several different styles to change them “on the fly” in your game (WIP).

# Example of creating a style

You can take the style from the DEMO as a basis and edit it to your liking:

```
my_style = new LuiStyle()
	.setMinSize(32, 32)
	.setPadding(16)
	.setRenderRegionOffset([0,0,1,3])
	.setFonts(fDemo, fDemo, fDebug)
	.setSprites(sUI_panel, sUI_button, sUI_panel_border, sUI_button_border)
	.setSpriteCheckbox(sUI_button, sUI_checkbox_pin, sUI_button_border)
	.setSpriteDropdownArrow(sUI_dropdown_arrow)
	.setSpriteRing(sRing, sRing)
	.setSpriteTabGroup(sUI_tabgroup, sUI_tab, sUI_tabgroup_border, sUI_tab_border)
	.setColors(c_white, c_white, c_gray, c_gray)
	.setColorValue(#45C952)
	.setColorHover(c_gray)
	.setColorFont(merge_colour(c_black, c_white, 0.2), c_gray)
	.setSounds(sndBasicClick);
```

Or like this:

```
my_style = new LuiStyle();
my_style.setMinSize(32, 32);
my_style.setPadding(16);
my_style.setRenderRegionOffset([0,0,1,3]);
my_style.setFonts(fDemo, fDemo, fDebug);
my_style.setSprites(sUI_panel, sUI_button, sUI_panel_border, sUI_button_border);
my_style.setSpriteCheckbox(sUI_button, sUI_checkbox_pin, sUI_button_border);
my_style.setSpriteDropdownArrow(sUI_dropdown_arrow);
my_style.setSpriteRing(sRing, sRing);
my_style.setSpriteTabGroup(sUI_tabgroup, sUI_tab, sUI_tabgroup_border, sUI_tab_border);
my_style.setColors(c_white, c_white, c_gray, c_gray);
my_style.setColorValue(#45C952);
my_style.setColorHover(c_gray);
my_style.setColorFont(merge_colour(c_black, c_white, 0.2), c_gray);
my_style.setSounds(sndBasicClick);
```

Or like this:

```
my_style = new LuiStyle();
with(my_style) {
	setMinSize(32, 32);
	setPadding(16);
	setRenderRegionOffset([0,0,1,3]);
	setFonts(fDemo, fDemo, fDebug);
	setSprites(sUI_panel, sUI_button, sUI_panel_border, sUI_button_border);
	setSpriteCheckbox(sUI_button, sUI_checkbox_pin, sUI_button_border);
	setSpriteDropdownArrow(sUI_dropdown_arrow);
	setSpriteRing(sRing, sRing);
	setSpriteTabGroup(sUI_tabgroup, sUI_tab, sUI_tabgroup_border, sUI_tab_border);
	setColors(c_white, c_white, c_gray, c_gray);
	setColorValue(#45C952);
	setColorHover(c_gray);
	setColorFont(merge_colour(c_black, c_white, 0.2), c_gray);
	setSounds(sndBasicClick);
}
```

Ultimately you definitely need to tie the style to your UI:

```
my_ui = new LuiMain();
my_ui.setStyle(my_style);
```

# Methods

//???//