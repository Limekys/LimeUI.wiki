# Events

## addEvent
Add a callback for a specific event
- **Arguments:** 
  - `_eventType` (`string`) - The event type ([constants of string](The event type (constants of strings e.g., LUI_EV_CREATE, LUI_EV_CLICK)) e.g., LUI_EV_CREATE, LUI_EV_CLICK)
  - `_callback` (`function`) - The callback function to execute
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.set(42)  

# Getters

## get
Get value of this element  
- **Returns:** `any` - The value stored in the element  
- **Example:** element.get()  

## getData
Get data struct or specified value from it  
- **Arguments:** `_key` (`string`) - Variable name (optional)  
- **Returns:** `struct` or `any` - The entire data struct if no key is provided, or the value associated with the key  
- **Example:** element.getData() or element.getData("key")  

## getStyle
Returns style struct of an element  
- **Returns:** `struct` - The style structure of the element  
- **Example:** element.getStyle()  

## getFirst
Get first element in content array  
- **Returns:** `struct` - The first element in the content array  
- **Example:** element.getFirst()  

## getLast
Get last element in content array  
- **Returns:** `struct` - The last element in the content array  
- **Example:** element.getLast()  

## getContainer
Get container element  
- **Returns:** `struct` - The container element holding this element  
- **Example:** element.getContainer()  

## getContent
Get content array  
- **Returns:** `array` - The content array of the container element  
- **Example:** element.getContent()  

# Setters

## set
Set value of this element  
- **Arguments:** `value` (`any`) - The value to set  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.set(42)  

## setData
Set data for the element  
- **Arguments:**  
  - `_key` (`string`) - Variable name  
  - `_value` (`any`) - Value to set  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setData("key", "value")  

## setName
Set element unique identifier name (Used to get element from main UI container via getElement())  
- **Arguments:** `_string` (`string`) - The unique name for the element  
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

## setPadding
Set flexpanel padding  
- **Arguments:** `_padding` (`real`) - The padding value  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setPadding(10)  

## setGap
Set flexpanel gap  
- **Arguments:** `_gap` (`real`) - The gap value  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setGap(5)  

## setBorder
Set flexpanel border  
- **Arguments:** `_border` (`real`) - The border value  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setBorder(2)  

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

## setFlexAlignContent
Set flexpanel align content (default is flexpanel_justify.start)  
- **Arguments:** `_flex_justify` (`constant.flexpanel_justify`) - The align content value (default: flexpanel_justify.start)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setFlexAlignContent(flexpanel_justify.space_between)  

## setFlexAlignSelf
Set flexpanel align self (default is flexpanel_align.auto)  
- **Arguments:** `_flex_align` (`constant.flexpanel_align`) - The align self value (default: flexpanel_align.auto)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setFlexAlignSelf(flexpanel_align.start)  

## setFlexDisplay
Set flexpanel display (flex or none) (default is flexpanel_display.flex)  
- **Arguments:** `_flex_display` (`constant.flexpanel_display`) - The display value (default: flexpanel_display.flex)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setFlexDisplay(flexpanel_display.none)  

## setContainer
Set container, sometimes the container may not be the element itself, but the element inside it (for example: LuiTab, LuiScrollPanel...)  
- **Arguments:** `_container` (`any`) - The container element  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setContainer(other_element)  

## setFocus
Set focus on an element  
- **Arguments:** None  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setFocus()  

## setTooltip
Set popup text to element when mouse is on it  
- **Arguments:** `_string` (`string`) - The tooltip text  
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
- **Arguments:** `_style` (`struct`) - The style structure to apply  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setStyle(some_interesting_style)  

## setStyleChilds
Set style for child elements  
- **Arguments:** `_style` (`struct`) - The style structure for child elements  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setStyleChilds(some_interesting_style)  

## setCallback
Set callback function  
- **Arguments:** `_callback` (`function`) - The callback function to set (optional)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setCallback(myCallback)  

## setVisible
Set element visibility (only visibility, not flex display)  
- **Arguments:** `_visible` (`bool`) - The visibility state (true/false)  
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

## setDepth
Sets a new depth value for the element and recalculates depth_array for itself and its children  
- **Arguments:** `_new_z` (`real`) - The new depth value  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.setDepth(10)  

## bringToFront
Brings the element to the front by setting a new maximum z value  
- **Arguments:** None  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.bringToFront()  

# System

## addContent
Add elements into the container of this element  
- **Arguments:** `elements` (`any` or `array`) - The element(s) to add (single element or array of elements)  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.addContent([childElement1, childElement2])  

## update
Updates all nested elements  
- **Arguments:** None  
- **Returns:** `bool` - False if the element is not visible, deactivated, or not in the visible region  
- **Example:** element.update()  

## render
Draws all nested elements  
- **Arguments:** None  
- **Returns:** None  
- **Example:** element.render()  

## centerContent
Centers the content by calling setFlexJustifyContent and setFlexAlignItems with centering  
- **Arguments:** None  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.centerContent()  

## removeFocus
Remove focus from element  
- **Arguments:** None  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.removeFocus()  

## activate
Activate an element  
- **Arguments:** None  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.activate()  

## deactivate
Deactivate an element  
- **Arguments:** None  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.deactivate()  

## updateMainUiSurface
Update main UI surface  
- **Arguments:** None  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.updateMainUiSurface()  

## updateMainUiFlex
Update main UI flex layout  
- **Arguments:** None  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.updateMainUiFlex()  

## isMouseHovered
Returns true if the mouse is hovered over this element  
- **Arguments:** None  
- **Returns:** `bool` - True if the mouse is hovered over the element  
- **Example:** element.isMouseHovered()  

## isMouseHoveredExc
Returns true if the mouse is hovered over this element, excluding all elements above it  
- **Arguments:** None  
- **Returns:** `bool` - True if the mouse is hovered over the element exclusively  
- **Example:** element.isMouseHoveredExc()  

## isMouseHoveredParents
Returns true if the mouse is hovered over this element and its parent  
- **Arguments:** None  
- **Returns:** `bool` - True if the mouse is hovered over the element and its parent  
- **Example:** element.isMouseHoveredParents()  

## isMouseHoveredChilds
Returns true if the mouse is hovered over the descendants of this element  
- **Arguments:** None  
- **Returns:** `bool` - True if the mouse is hovered over the element or its descendants  
- **Example:** element.isMouseHoveredChilds()  

## hide
Set visible to false and flex display to none  
- **Arguments:** None  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.hide()  

## show
Set visible to true and flex display to flex  
- **Arguments:** None  
- **Returns:** `self` - The element itself for chaining  
- **Example:** element.show()  

## destroyContent
Destroys all nested elements  
- **Arguments:** None  
- **Returns:** None  
- **Example:** element.destroyContent()  

## destroy
Destroys self and all nested elements  
- **Arguments:** None  
- **Returns:** None  
- **Example:** element.destroy()  