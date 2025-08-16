> LIMEUI_VERSION "2025.08.14_ALPHA"

LimeUI has an event listener system. By default, each element already has its own events for calling the element's special functionality. However, you can add your own events to any elements when designing the UI.

# List of events
```
LUI_EV_CREATE // Triggered after the element is added to a parent
LUI_EV_DESTROY // Called when the element is deleted, e.g., to clean up resources
LUI_EV_CONTENT_UPDATE // Triggered when elements are added or removed inside
LUI_EV_MOUSE_LEFT // Triggered while the left mouse button is held on the element
LUI_EV_MOUSE_LEFT_PRESSED // Triggered once when the left mouse button is pressed
LUI_EV_MOUSE_LEFT_RELEASED // Triggered once when the left mouse button is released
LUI_EV_MOUSE_WHEEL // Triggered when the mouse wheel is scrolled
LUI_EV_MOUSE_ENTER // Triggered once when the mouse enters the element
LUI_EV_MOUSE_LEAVE // Triggered once when the mouse leaves the element
LUI_EV_KEYBOARD_INPUT // Triggered during keyboard input when the element is focused
LUI_EV_KEYBOARD_RELEASE // Triggered when a keyboard key is released while focused
LUI_EV_POSITION_UPDATE // Triggered when the element changes its position
LUI_EV_FOCUS_SET // Triggered once when the element gains focus
LUI_EV_FOCUS_REMOVE // Triggered once when the element loses focus
LUI_EV_VALUE_UPDATE // Triggered when the element's value changes
LUI_EV_SHOW // Triggered when the element becomes visible
LUI_EV_HIDE // Triggered when the element becomes invisible
LUI_EV_SIZE_UPDATE // Triggered when the element changes its size
LUI_EV_DRAGGING // Triggered while the element is being dragged (returns the structure with the new coordinates of the element or mouse)
LUI_EV_DRAG_START // Triggered once when dragging starts
LUI_EV_DRAG_END // Triggered once when dragging ends
LUI_EV_CLICK // Triggered when the element is clicked (full press-release cycle)
```

# Functions

## addEvent
_Description:_

Add a callback for a specific event

_Syntax:_
```
addEvent(_eventType, _callback);
```


# Examples
## Click on image
```
spr_car_1 = new LuiImage( , , , , "sCar", sCar);
spr_car_1.addEvent(LUI_EV_CLICK, function(_element) {
    print($"Clicked on image {_element.name}!")
});
```