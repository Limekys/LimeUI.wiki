# Getters

## get
Get value of this element  
- **Returns:** `any` - The value stored in the element  
- **Example:** element.get()  

## getStyle
Returns style struct of an element  
- **Returns:** `struct` - The style structure of the element  
- **Example:** element.getStyle()  

## getFirst
Get first element in content array  
- **Returns:** `any` - The first element in the content array  
- **Example:** element.getFirst()  

## getLast
Get last element in content array  
- **Returns:** `any` - The last element in the content array  
- **Example:** element.getLast()  

## getContainer
Get container element  
- **Returns:** `any` - The container element holding this element  
- **Example:** element.getContainer()  

## getTopmostElement
Returns topmost element on UI  
- **Returns:** `any` - The topmost element in the UI hierarchy  
- **Example:** element.getTopmostElement()  

# Setters

## set
Set value of this element  
- **Arguments:** `value` (`any`) - The value to set  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.set(42)  

## setName
Set element unique identificator name (Used for get element from main ui container via getElement())  
- **Arguments:** `string` (`string`) - The unique name for the element  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setName("myElement")  

## setPositionType
Set flexpanel(element) position type (default is flexpanel_position_type.relative)  
- **Arguments:** `_type` (`constant.flexpanel_position_type`) - The position type for the flexpanel (default: flexpanel_position_type.relative)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setPositionType(flexpanel_position_type.absolute)  

## setPosX
Set flexpanel(element) X position  
- **Arguments:** `_x` (`real`) - The X position value (default: LUI_AUTO)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setPosX(100)  

## setPosY
Set flexpanel(element) Y position  
- **Arguments:** `_y` (`real`) - The Y position value (default: LUI_AUTO)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setPosY(200)  

## setPosR
Set flexpanel(element) right position  
- **Arguments:** `_r` (`real`) - The right position value (default: LUI_AUTO)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setPosR(50)  

## setPosB
Set flexpanel(element) bottom position  
- **Arguments:** `_b` (`real`) - The bottom position value (default: LUI_AUTO)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setPosB(75)  

## setPosition
Set flexpanel(element) position  
- **Arguments:**  
  - `_x` (`real`) - The X position value (default: LUI_AUTO)  
  - `_y` (`real`) - The Y position value (default: LUI_AUTO)  
  - `_r` (`real`) - The right position value (default: LUI_AUTO)  
  - `_b` (`real`) - The bottom position value (default: LUI_AUTO)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setPosition(100, 200, 50, 75)  

## setWidth
Set flexpanel(element) width  
- **Arguments:** `_width` (`real`) - The width value (default: LUI_AUTO)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setWidth(300)  

## setHeight
Set flexpanel(element) height  
- **Arguments:** `_height` (`real`) - The height value (default: LUI_AUTO)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setHeight(150)  

## setSize
Set flexpanel(element) size  
- **Arguments:**  
  - `_width` (`real`) - The width value (default: LUI_AUTO)  
  - `_height` (`real`) - The height value (default: LUI_AUTO)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setSize(300, 150)  

## setMinWidth
Set flexpanel(element) min width  
- **Arguments:** `_min_width` (`real`) - The minimum width value (default: LUI_AUTO)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setMinWidth(100)  

## setMaxWidth
Set flexpanel(element) max width  
- **Arguments:** `_max_width` (`real`) - The maximum width value (default: LUI_AUTO)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setMaxWidth(500)  

## setMinHeight
Set flexpanel(element) min height  
- **Arguments:** `_min_height` (`real`) - The minimum height value (default: LUI_AUTO)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setMinHeight(50)  

## setMaxHeight
Set flexpanel(element) max height  
- **Arguments:** `_max_height` (`real`) - The maximum height value (default: LUI_AUTO)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setMaxHeight(400)  

## setMinMaxSize
Set flexpanel(element) min/max sizes  
- **Arguments:**  
  - `_min_width` (`real`) - The minimum width value (default: LUI_AUTO)  
  - `_max_width` (`real`) - The maximum width value (default: LUI_AUTO)  
  - `_min_height` (`real`) - The minimum height value (default: LUI_AUTO)  
  - `_max_height` (`real`) - The maximum height value (default: LUI_AUTO)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setMinMaxSize(100, 500, 50, 400)  

## setFlexPadding
Set flexpanel padding  
- **Arguments:** `_padding` (`real`) - The padding value  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setFlexPadding(10)  

## setFlexBorder
Set flexpanel border  
- **Arguments:**  
  - `_edge` (`constant.flexpanel_edge`) - The edge to apply the border to  
  - `_border` (`real`) - The border value  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setFlexBorder(flexpanel_edge.all_edges, 2)  

## setFlexGap
Set flexpanel gap  
- **Arguments:** `_gap` (`real`) - The gap value  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setFlexGap(5)  

## setFlexDirection
Set flexpanel direction (default is flexpanel_flex_direction.column)  
- **Arguments:** `_direction` (`constant.flexpanel_flex_direction`) - The flex direction value (default: flexpanel_flex_direction.column)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setFlexDirection(flexpanel_flex_direction.row)  

## setFlexWrap
Set flexpanel wrap type (default is flexpanel_wrap.no_wrap)  
- **Arguments:** `_wrap` (`constant.flexpanel_wrap`) - The wrap type value (default: flexpanel_wrap.no_wrap)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setFlexWrap(flexpanel_wrap.wrap)  

## setFlexGrow
Set flexpanel grow (default is 1)  
- **Arguments:** `_grow` (`real`) - The grow value (default: 1)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setFlexGrow(0.5)  

## setFlexShrink
Set flexpanel shrink type (default is 1)  
- **Arguments:** `_shrink` (`real`) - The shrink value (default: 1)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setFlexShrink(0)  

## setFlexJustifyContent
Set flexpanel justify content (default is flexpanel_justify.start)  
- **Arguments:** `_flex_justify` (`constant.flexpanel_justify`) - The justify content value (default: flexpanel_justify.start)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setFlexJustifyContent(flexpanel_justify.center)  

## setFlexAlignItems
Set flexpanel align items (default is flexpanel_align.stretch)  
- **Arguments:** `_flex_align` (`constant.flexpanel_align`) - The align items value (default: flexpanel_align.stretch)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setFlexAlignItems(flexpanel_align.center)  

## setFlexAlignSelf
Set flexpanel align self  
- **Arguments:** `_flex_align` (`constant.flexpanel_align`) - The align self value  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setFlexAlignSelf(flexpanel_align.start)  

## setFlexAlignContent
Set flexpanel align content (default is flexpanel_justify.start)  
- **Arguments:** `_flex_justify` (`constant.flexpanel_justify`) - The align content value (default: flexpanel_justify.start)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setFlexAlignContent(flexpanel_justify.space_between)  

## setFlexDisplay
Set flexpanel display(flex) or not(none) (default is flexpanel_display.flex)  
- **Arguments:** `_flex_display` (`constant.flexpanel_display`) - The display value (default: flexpanel_display.flex)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setFlexDisplay(flexpanel_display.none)  

## setContainer
Set container, Sometimes the container may not be the element itself, but the element inside it (for example: LuiTab, LuiScrollPanel...)  
- **Arguments:** `_container` (`any`) - The container element  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setContainer(other_element)  

## setFocus
Set focus on an element  
- **Arguments:** -  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setFocus()  

## setTooltip
Set popup text to element when mouse on it  
- **Arguments:** `string` (`string`) - The tooltip text  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setTooltip("Click me!")  

## setBinding
Binds the object/struct variable to the element value  
- **Arguments:**  
  - `_source` (`any`) - The source object or struct  
  - `_variable` (`string`) - The variable name to bind  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setBinding(obj, "value")  

## setStyle
Set style  
- **Arguments:** `style` (`struct`) - The style structure to apply  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setStyle(some_interesting_style)  

## setStyleChilds
Set style for child elements  
- **Arguments:** `style` (`struct`) - The style structure for child elements  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setStyleChilds(some_interesting_style)  

## setCallback
Set callback function  
- **Arguments:** `callback_function` (`function`) - The callback function to set  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setCallback(myCallback)  

## setVisible
Set element visibility  
- **Arguments:** `visible` (`bool`) - The visibility state (true/false)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setVisible(false)  

## setVisibilitySwitching
Enable or disable visibility switching by function setVisible()  
- **Arguments:** `_allow` (`bool`) - Allow visibility switching (true/false)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setVisibilitySwitching(true)  

## setRenderRegionOffset
Set offset region for render content  
- **Arguments:** `_region` (`struct` or `array`) - The region offset (struct {left, right, top, bottom} or array [left, right, top, bottom])  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setRenderRegionOffset({left: 10, right: 10, top: 20, bottom: 20})  

## setMouseIgnore
Enables/Disables mouse ignore mode  
- **Arguments:** `_ignore` (`bool`) - Mouse ignore state (default: true)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setMouseIgnore(true)  

# System

## addContent
Added elements into container of these element  
- **Arguments:**  
  - `elements` (`any` or `array`) - The element(s) to add (single element or array of elements)  
  - `_custom_padding` (`real`) - Custom padding value (default: LUI_AUTO)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.addContent([childElement1, childElement2])  

## centerContent
Centers the content. Calls setFlexJustifyContent and setFlexAlignItems with centering  
- **Arguments:** -  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.centerContent()  

## removeFocus
Remove focus from element  
- **Arguments:** -  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.removeFocus()  

## activate
Activate an element  
- **Arguments:** -  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.activate()  

## deactivate
Deactivate an element  
- **Arguments:** -  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.deactivate()  

## destroy
Destroys self and all nested elements  
- **Arguments:** -  
- **Returns:** - - No return value  
- **Example:** element.destroy()  

## destroyContent
Destroys all nested elements  
- **Arguments:** -  
- **Returns:** - - No return value  
- **Example:** element.destroyContent()  