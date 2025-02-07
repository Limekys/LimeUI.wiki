# Constructor

Styles set the overall look of the entire UI. The LuiStyles constructor contains variables for sprites, colors, and other settings. Styles must be set before creating your UI, otherwise none of the elements will be visible, as almost every value is undefined by default. You can also create several different styles to change them “on the fly” in the future. Here is a general view of the constructor:

```
function LuiStyle(_style) constructor {
	//Fonts
	font_default = _style[$ "font_default"] ?? undefined;
	font_buttons = _style[$ "font_buttons"] ?? undefined;
	font_sliders = _style[$ "font_sliders"] ?? undefined;
	font_debug = _style[$ "font_debug"] ?? undefined;
	//Sprites
	sprite_panel = _style[$ "sprite_panel"] ?? undefined;
	sprite_panel_border = _style[$ "sprite_panel_border"] ?? undefined;
	sprite_textbox = _style[$ "sprite_textbox"] ?? undefined;
	sprite_textbox_border = _style[$ "sprite_textbox_border"] ?? undefined;
	sprite_button = _style[$ "sprite_button"] ?? undefined;
	sprite_button_border = _style[$ "sprite_button_border"] ?? undefined;
	sprite_checkbox = _style[$ "sprite_checkbox"] ?? undefined;
	sprite_checkbox_pin = _style[$ "sprite_checkbox_pin"] ?? undefined;
	sprite_checkbox_border = _style[$ "sprite_checkbox_border"] ?? undefined;
	sprite_progress_bar = _style[$ "sprite_progress_bar"] ?? undefined;
	sprite_progress_bar_value = _style[$ "sprite_progress_bar_value"] ?? undefined;
	sprite_progress_bar_border = _style[$ "sprite_progress_bar_border"] ?? undefined;
	sprite_slider_knob = _style[$ "sprite_slider_knob"] ?? undefined;
	sprite_slider_knob_border = _style[$ "sprite_slider_knob_border"] ?? undefined;
	sprite_scroll_slider = _style[$ "sprite_scroll_slider"] ?? undefined;
	sprite_scroll_slider_back = _style[$ "sprite_scroll_slider_back"] ?? undefined;
	sprite_dropdown = _style[$ "sprite_dropdown"] ?? undefined;
	sprite_dropdown_border = _style[$ "sprite_dropdown_border"] ?? undefined;
	sprite_dropdown_item = _style[$ "sprite_dropdown_item"] ?? undefined;
	sprite_dropdown_item_border = _style[$ "sprite_dropdown_item_border"] ?? undefined;
	sprite_dropdown_arrow = _style[$ "sprite_dropdown_arrow"] ?? undefined;
	sprite_tab = _style[$ "sprite_tab"] ?? undefined;
	sprite_tab_border = _style[$ "sprite_tab_border"] ?? undefined;
	sprite_tabgroup = _style[$ "sprite_tabgroup"] ?? undefined;
	sprite_tabgroup_border = _style[$ "sprite_tabgroup_border"] ?? undefined;
	sprite_tooltip = _style[$ "sprite_tooltip"] ?? undefined;
	sprite_tooltip_border = _style[$ "sprite_tooltip_border"] ?? undefined;
	//Colors
	color_font = _style[$ "color_font"] ?? c_black;
	color_font_hint = _style[$ "color_font_hint"] ?? c_gray;
	color_main = _style[$ "color_main"] ?? c_white;
	color_border = _style[$ "color_border"] ?? c_gray;
	color_button = _style[$ "color_button"] ?? c_white;
	color_button_border = _style[$ "color_button_border"] ?? c_gray;
	color_hover = _style[$ "color_hover"] ?? c_gray; //mixes the color of the main color of this element by 50%
	color_checkbox = _style[$ "color_checkbox"] ?? c_white;
	color_checkbox_pin = _style[$ "color_checkbox_pin"] ?? #45C952;
	color_checkbox_border = _style[$ "color_checkbox_border"] ?? c_gray;
	color_progress_bar = _style[$ "color_progress_bar"] ?? c_white;
	color_progress_bar_value = _style[$ "color_progress_bar_value"] ?? #45C952;
	color_progress_bar_border = _style[$ "color_progress_bar_border"] ?? c_gray;
	color_textbox = _style[$ "color_textbox"] ?? c_white;
	color_textbox_border = _style[$ "color_textbox_border"] ?? c_dkgray;
	color_scroll_slider = _style[$ "color_scroll_slider"] ?? c_white;
	color_scroll_slider_back = _style[$ "color_scroll_slider_back"] ?? c_gray;
	color_dropdown = _style[$ "color_dropdown"] ?? c_white;
	color_dropdown_border = _style[$ "color_dropdown_border"] ?? c_gray;
	color_dropdown_item = _style[$ "color_dropdown_item"] ?? c_gray;
	color_dropdown_item_border = _style[$ "color_dropdown_item_border"] ?? c_gray;
	color_dropdown_arrow = _style[$ "color_dropdown_arrow"] ?? c_gray;
	color_tooltip = _style[$ "color_tooltip"] ?? c_black;
	color_tooltip_border = _style[$ "color_tooltip_border"] ?? c_black;
	//Sounds
	sound_click = _style[$ "sound_click"] ?? undefined;
	//Settings
	default_min_width = _style[$ "default_min_width"] ?? 32;
	default_min_height = _style[$ "default_min_height"] ?? 32;
	padding = _style[$ "padding"] ?? 16;
	checkbox_pin_margin = _style[$ "checkbox_pin_margin"] ?? 0;
	scroll_step = _style[$ "scroll_step"] ?? 32;
	scroll_surface_offset = _style[$ "scroll_surface_offset"] ?? [0,0,0,0];
	textbox_cursor = _style[$ "textbox_cursor"] ?? "|";
	textbox_password = _style[$ "textbox_password"] ?? "•";
	//Render functions
	sprite_render_function = _style[$ "sprite_render_function"] ?? undefined; //function(_sprite, _subimg, _x, _y, _width, _height, _color, _alpha)
	//Animations (WIP)
	anim_on_create = _style[$ "anim_on_create"] ?? LUI_ANIM.none;
	anim_on_destroy = _style[$ "anim_on_destroy"] ?? LUI_ANIM.none;
	anim_on_mouse_enter = _style[$ "anim_on_mouse_enter"] ?? LUI_ANIM.none;
	anim_on_mouse_leave = _style[$ "anim_on_mouse_leave"] ?? LUI_ANIM.none;
}
```

# Example of creating a style

You can take the style from the DEMO as a basis and edit it to your liking:
```
my_style = {
	//Fonts
	font_default : fDemo,
	font_buttons : fDemo,
	font_sliders : fDemo,
	font_debug : fDebug,
	//Sprites
	sprite_panel : sUI_panel,
	sprite_panel_border : sUI_panel_border,
	sprite_textbox : sUI_textbox,
	sprite_textbox_border : sUI_textbox_border,
	sprite_button : sUI_button,
	sprite_button_border : sUI_button_border,
	sprite_checkbox : sUI_button,
	sprite_checkbox_pin : sUI_checkbox_pin,
	sprite_checkbox_border : sUI_button_border,
	sprite_progress_bar : sUI_panel,
	sprite_progress_bar_value : sUI_panel,
	sprite_progress_bar_border : sUI_panel_border,
	sprite_slider_knob : sUI_panel,
	sprite_slider_knob_border : sUI_panel_border,
	sprite_scroll_slider : sUI_scroll_slider,
	sprite_scroll_slider_back : sUI_scroll_slider,
	sprite_dropdown : sUI_button,
	sprite_dropdown_border : sUI_button_border,
	sprite_dropdown_item : sUI_button,
	sprite_dropdown_item_border : sUI_button_border,
	sprite_dropdown_arrow : sUI_dropdown_arrow,
	sprite_tab : sUI_tab,
	sprite_tab_border : sUI_tab_border,
	sprite_tabgroup : sUI_tabgroup,
	sprite_tabgroup_border : sUI_tabgroup_border,
        sprite_tooltip : sUI_panel,
	sprite_tooltip_border : sUI_panel_border,
	//Colors
	color_font : merge_colour(c_black, c_white, 0.2),
	color_font_hint : c_gray,
	color_main : c_white,
	color_border : merge_colour(c_white, c_black, 0.5),
	color_button : c_white,
	color_button_border : merge_colour(c_white, c_black, 0.5),
	color_hover : c_gray,
	color_checkbox : c_white,
	color_checkbox_pin : #45C952,
	color_checkbox_border : merge_colour(c_white, c_black, 0.5),
	color_progress_bar : c_white,
	color_progress_bar_value : #45C952,
	color_progress_bar_border : merge_colour(c_white, c_black, 0.5),
	color_textbox : c_white,
	color_textbox_border : merge_colour(c_white, c_dkgray, 0.5),
	color_scroll_slider : c_white,
	color_scroll_slider_back : c_gray,
	color_dropdown : c_white,
	color_dropdown_border : merge_colour(c_white, c_black, 0.5),
        color_dropdown_item : c_white,
        color_dropdown_item_border : merge_colour(c_white, c_black, 0.5),
	color_dropdown_arrow : merge_colour(c_white, c_black, 0.5),
	color_tooltip : c_white,
	color_tooltip_border : merge_colour(c_white, c_black, 0.5),
	//Sounds
	sound_click : sndBasicClick,
	//Settings
	default_min_width : 32,
	default_min_height : 32,
	padding : 16,
	checkbox_pin_margin : 4,
	scroll_step : 32,
	scroll_surface_offset : [0,0,1,3],
	textbox_cursor : "|",
	textbox_password : "•"
};
```
Add or remove extra lines with specified sprites, e.g. remove all "sprite_..._border" if you don't need them and you have sprite frames drawn directly in each sprite.

Or you can create an empty style using the constructor like this:
```
my_style = new LuiStyle();
```
And then describe the style like this:
```
my_style.default_min_width = 32;
my_style.default_min_height = 32;
my_style.sprite_panel = sUI_panel;
my_style.color_main = c_white;
...
```
# Conclusion
Ultimately you definitely need to tie the style to your UI:
```
my_ui = new LuiMain();
my_ui.setStyle(my_style);
```