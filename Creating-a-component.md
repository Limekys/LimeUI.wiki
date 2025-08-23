> LIMEUI_VERSION "2025.08.17"

# Component structure
You can design your components however you like, but I prefer to stick to this structure for each component. Each component must inherit from LuiBase at a minimum.
```gml
///@desc Component description
/// Available parameters:
/// parameter1
/// ...
///@arg {Struct} [_params] Struct with parameters
function LuiComponent(_params = {}) : LuiBase(_params) constructor {
	
	// Change base variables from LuiBase
	self.can_drag = false;
    ...

	// Custom components params
    self.parameter1 = _params[$ "parameter1"] ?? true;
    ...
	
    // Component variables
    self.component_variable1 = false;
    ...

    // Public params methods for chaining
    static setParameter1 = function(_value) {
		self.parameter1 = _value;
		return self;
	}
    ...

    // Private component methods
    ///@ignore
	static _privateMethod = function() {
		...
	}
    ...
	
    // Render method for drawing component
	self.draw = function() {
		...
	}
	
    // Events (LUI_EV_CREATE at start and LUI_EV_DESTROY at end and other events between)
	self.addEvent(LUI_EV_CREATE, function(_e) {
		...
	});
	
    ...

    self.addEvent(LUI_EV_DESTROY, function(_e) {
		...
	});
}
```

# Inheritance
//???//

# Custom container
//???//

# Other
//???//