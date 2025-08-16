> LIMEUI_VERSION "2025.08.16"

# Constructor

Styles set the overall look of the entire UI. The LuiStyles constructor contains variables for sprites, colors, sounds, fonts and other settings. Styles must be set before creating your UI, otherwise none of the elements will be visible, as almost every value is undefined by default. You can also create several different styles to change them “on the fly” in your game (WIP).

# Example of creating a style

You can take the style from the DEMO as a basis and edit it to your liking:

```
// Create Dark style theme
demo_style_dark = new LuiStyle()
	.setMinSize(32, 32)
	.setPadding(16)
	.setRenderRegionOffset([0,0,1,3])
	.setFonts(fDemo, fDemo, fDebug)
	.setSprites(sUI_panel, sUI_button, sUI_panel_border, sUI_button_border)
	.setSpriteCheckbox(sUI_button, sUI_checkbox_pin, sUI_button_border)
	.setSpriteToggleSwitch(sToggleSwitch, sToggleSwitchSlider, sToggleSwitchBorder, sToggleSwitchSliderBorder)
	.setSpriteComboBoxArrow(sUI_ComboBoxArrow)
	.setSpriteRing(sRing, sRing)
	.setSpriteTabs(sUI_tabs, sUI_tab, sUI_tabs_border, sUI_tab_border)
	.setColors(#393c4f, #393c4f, merge_color(#393c4f, c_black, 0.1), #3a7d44, merge_color(#393c4f, c_black, 0.5))
	.setColorAccent(#3a7d44)
	.setColorHover(c_gray)
	.setColorText(merge_color(c_white, #393c4f, 0.2), #77726e)
	.setSounds(sndBasicClick);
```

Or like this:

```
demo_style_dark = new LuiStyle();
demo_style_dark.setMinSize(32, 32);
demo_style_dark.setPadding(16);
demo_style_dark.setRenderRegionOffset([0,0,1,3]);
demo_style_dark.setFonts(fDemo, fDemo, fDebug);
demo_style_dark.setSprites(sUI_panel, sUI_button, sUI_panel_border, sUI_button_border);
demo_style_dark.setSpriteCheckbox(sUI_button, sUI_checkbox_pin, sUI_button_border);
demo_style_dark.setSpriteToggleSwitch(sToggleSwitch, sToggleSwitchSlider, sToggleSwitchBorder, sToggleSwitchSliderBorder);
demo_style_dark.setSpriteComboBoxArrow(sUI_ComboBoxArrow);
demo_style_dark.setSpriteRing(sRing, sRing);
demo_style_dark.setSpriteTabs(sUI_tabs, sUI_tab, sUI_tabs_border, sUI_tab_border);
demo_style_dark.setColors(#393c4f, #393c4f, merge_color(#393c4f, c_black, 0.1), #3a7d44, merge_color(#393c4f, c_black, 0.5));
demo_style_dark.setColorAccent(#3a7d44);
demo_style_dark.setColorHover(c_gray);
demo_style_dark.setColorText(merge_color(c_white, #393c4f, 0.2), #77726e);
demo_style_dark.setSounds(sndBasicClick);
```

Or like this:

```
demo_style_dark = new LuiStyle();
with(demo_style_dark) {
	setMinSize(32, 32);
	setPadding(16);
	setRenderRegionOffset([0,0,1,3]);
	setFonts(fDemo, fDemo, fDebug);
	setSprites(sUI_panel, sUI_button, sUI_panel_border, sUI_button_border);
	setSpriteCheckbox(sUI_button, sUI_checkbox_pin, sUI_button_border);
	setSpriteToggleSwitch(sToggleSwitch, sToggleSwitchSlider, sToggleSwitchBorder, sToggleSwitchSliderBorder);
	setSpriteComboBoxArrow(sUI_ComboBoxArrow);
	setSpriteRing(sRing, sRing);
	setSpriteTabs(sUI_tabs, sUI_tab, sUI_tabs_border, sUI_tab_border);
	setColors(#393c4f, #393c4f, merge_color(#393c4f, c_black, 0.1), #3a7d44, merge_color(#393c4f, c_black, 0.5));
	setColorAccent(#3a7d44);
	setColorHover(c_gray);
	setColorText(merge_color(c_white, #393c4f, 0.2), #77726e);
	setSounds(sndBasicClick);
}
```

Ultimately you definitely need to tie the style to your UI:

```
my_ui = new LuiMain().setStyle(demo_style_dark);
```

# Methods

//???//