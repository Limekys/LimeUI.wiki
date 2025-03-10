# Main

## update
All logic of UI (Should be placed in Step event)  
- **Arguments:** -  
- **Returns:** - - No return value  
- **Example:** main_ui.update()  

## render
Draw UI (Should be placed in Draw GUI event)  
- **Arguments:** -  
- **Returns:** - - No return value  
- **Example:** main_ui.render()  

## renderDebug
Drawing debug info of an element and its children  
- **Arguments:** -  
- **Returns:** - - No return value  
- **Example:** main_ui.renderDebug()  

# Checkers

## isInteracting
Return true if we interacting with UI at the moment with mouse or keyboard  
- **Arguments:** -  
- **Returns:** `bool` - True if interacting with UI, false otherwise  
- **Example:** main_ui.isInteracting()  

## isInteractingMouse
Return true if we interacting with UI at the moment with mouse  
- **Arguments:** -  
- **Returns:** `bool` - True if interacting with UI via mouse, false otherwise  
- **Example:** main_ui.isInteractingMouse()  

## isInteractingKeyboard
Return true if we interacting with UI at the moment with keyboard  
- **Arguments:** -  
- **Returns:** `bool` - True if interacting with UI via keyboard, false otherwise  
- **Example:** main_ui.isInteractingKeyboard()  

# Getters

## getElement
Get element by name  
- **Arguments:** -  
- **Returns:** `any` - The element with the specified name, or undefined if not found  
- **Example:** main_ui.getElement()  