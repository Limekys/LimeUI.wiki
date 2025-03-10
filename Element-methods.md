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

* set(value) - Set value of this element.
* setName(string) - Set element unique identificator name (Used for get element from main ui container via getElement())
* setPositionType - Set flexpanel(element) position type (default is flexpanel_position_type.relative)
* setPosX - Set flexpanel(element) X position
* setPosY - Set flexpanel(element) Y position
* setPosR - Set flexpanel(element) right position
* setPosB - Set flexpanel(element) bottom position
* setPosition - Set flexpanel(element) position
* setWidth - Set flexpanel(element) width
* setHeight - Set flexpanel(element) height
* setSize - Set flexpanel(element) size
* setMinWidth - Set flexpanel(element) min width
* setMaxWidth - Set flexpanel(element) max width
* setMinHeight - Set flexpanel(element) min height
* setMaxHeight - Set flexpanel(element) max height
* setMinMaxSize - Set flexpanel(element) min/max sizes
* setFlexPadding - Set flexpanel padding
* setFlexBorder - Set flexpanel border
* setFlexGap - Set flexpanel gap
* setFlexDirection - Set flexpanel direction (default is flexpanel_flex_direction.column)
* setFlexWrap - Set flexpanel wrap type (default is flexpanel_wrap.no_wrap)
* setFlexGrow - Set flexpanel grow (default is 1)
* setFlexShrink - Set flexpanel shrink type (default is 1)
* setFlexJustifyContent - Set flexpanel justify content (default is flexpanel_justify.start)
* setFlexAlignItems - Set flexpanel align items (default is flexpanel_align.stretch)
* setFlexAlignSelf - Set flexpanel align self
* setFlexAlignContent - Set flexpanel align content (default is flexpanel_justify.start)
* setFlexDisplay - Set flexpanel display(flex) or not(none) (default is flexpanel_display.flex)
* setContainer - Set container, Sometimes the container may not be the element itself, but the element inside it (for example: LuiTab, LuiScrollPanel...)
* setFocus() - Set focus on an element.
* setTooltip(string) - Set popup text to element when mouse on it.
* setBinding(_source, _variable) - Binds the object/struct variable to the element value.
* setStyle(style) - Set style
* setStyleChilds(style) - Set style for child elements
* setCallback(callback_function) - Set callback function
* setNeedToUpdateContent(update_parent) - Set flag to update content
* setVisible(visible) - Set element visibility
* setVisibilitySwitching(_allow) - Enable or disable visibility switching by function setVisible()
* setRenderRegionOffset(_region) - Set offset region for render content
* setMouseIgnore(_ignore) - Enables/Disables mouse ignore mode

# System

* addContent(elements) - Added elements into container of these element
* centerContent - Centers the content. Calls setFlexJustifyContent and setFlexAlignItems with centering
* removeFocus() - Remove focus from element
* activate() - Activate an element
* deactivate() - Deactivate an element
* destroy() - Destroys self and all nested elements
* destroyContent() - Destroys all nested elements