# Main

## update
All logic of UI (Should be placed in Step event)  
- **Example:** main_ui.update()  

## render
Draw UI (Should be placed in Draw GUI event)  
- **Example:** main_ui.render()

## animate
Create animation for any variables of target element
- **Example:** self.main_ui.animate(self, "slider_xoffset", _target_slider_xoffset, _anim_speed);

# Checkers

## isInteracting
Return true if we interacting with UI at the moment with mouse or keyboard  
- **Returns:** `bool` - True if interacting with UI, false otherwise  
- **Example:** main_ui.isInteracting()  

## isInteractingMouse
Return true if we interacting with UI at the moment with mouse  
- **Returns:** `bool` - True if interacting with UI via mouse, false otherwise  
- **Example:** main_ui.isInteractingMouse()  

## isInteractingKeyboard
Return true if we interacting with UI at the moment with keyboard  
- **Returns:** `bool` - True if interacting with UI via keyboard, false otherwise  
- **Example:** main_ui.isInteractingKeyboard()  

# Getters

## getElement
Get element by name  
- **Arguments:** `_name`(`string`) - Element name to find
- **Returns:** `any` - The element with the specified name, or undefined if not found  
- **Example:** main_ui.getElement("btnExit")  