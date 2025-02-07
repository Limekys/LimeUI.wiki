//???//

# Getters:

* get() - Get value of this element
* getStyle() - Returns style struct of an element
* getFirst() - Get first element in content array
* getLast() - Get last element in content array
* getContainer() - Get container element
* getTopmostElement() - Returns topmost element on UI

# Setters:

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

# System:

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