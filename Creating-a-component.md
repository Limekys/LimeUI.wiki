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

    // Params methods for chaining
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

    // Public component methods
	static publicMethod = function() {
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
You can inherit components from each other, as implemented, for example, with LuiSlider, which inherits from LuiProgressBar. The inherited component naturally inherits all parent variables, as well as its events, so there is no need to call the logic in the events of the inherited component.
```gml
function LuiSlider(_params = {}) : LuiProgressBar(_params) constructor {
    ...
}
```

# Custom container
You can create a custom container for elements, as implemented, for example, in LuiScrollPanel, where the actual container is a container that is created inside LuiScrollPanel and moves up and down.
To do this, you need to create a new container inside the component and override the addContent function. If necessary, you can also copy the original function for adding elements.
```gml
function LuiScrollPanel(_params = {}) : LuiBase(_params) constructor {
	
    ...

	self.scroll_container = undefined;
	
	///@desc Change getContainer function for compatibility with setFlex... functions
	self.getContainer = function() {
		self._initScrollContainer();
		return self.container;
	}
	
	///@desc Create container
	///@ignore
	static _initScrollContainer = function() {
		if is_undefined(self.scroll_container) {
			self.scroll_container = new LuiAbsoluteContainer({x: 0, y: 0});
			self.setContainer(self.scroll_container);
		}
	}
	
	///@desc Original addContent for compatibility
	self.addContentOriginal = method(self, addContent);
	
	///@desc Redirect addContent
	self.addContent = function(elements) {
		self._initScrollContainer();
		self.scroll_container.addContent(elements);
		return self;
	}
	
    ...
	
	self.addEvent(LUI_EV_CREATE, function(_e) {
		_e._initScrollContainer();
		_e.addContentOriginal(_e.scroll_container);
	});
	
	self.addEvent(LUI_EV_DESTROY, function(_e) {
		if !is_undefined(_e.scroll_container) {
			_e.scroll_container.destroy();
		}
	});
}
```
