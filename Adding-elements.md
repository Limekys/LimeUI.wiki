At the moment LimeUI is designed so that each element has a method addContent. It is quite functional and allows you to add both one element and several elements, both at once with the help of chain functions and individually. The main thing is the order in writing the code!

***

# Basic
For example, to add 1 element to the screen, let it be an ordinary button, we just need to call the addContent method of the element you need and write it as a parameter of this method:
```
game_ui.addContent(hello_button);
```
![image](https://github.com/user-attachments/assets/76f27db0-71d0-4ad1-8568-bc1c5bfed515)

We can add a few items separately:
```
game_ui.addContent(hello_button);
game_ui.addContent(second_button);
game_ui.addContent(third_button);
```
![image](https://github.com/user-attachments/assets/48836087-2d45-46c5-baf3-1d30ef88b27e)

But you can also add multiple items at once, to do so, send them as an array, this will produce the same result as the previous variant of adding elements:
```
game_ui.addContent([
	hello_button,
	second_button,
	third_button,
]);
```
![image](https://github.com/user-attachments/assets/48836087-2d45-46c5-baf3-1d30ef88b27e)

***

# Chain method
The main feature of the LimeUI system is the ability to add elements in a chain, not just separately. Here is an example of adding elements to a chain:
```
game_ui.addContent([
	hello_button,
	new LuiPanel().addContent([
		second_button,
		new LuiPanel().addContent([
			third_button
		])
	])
]);
```
![image](https://github.com/user-attachments/assets/c60a55fb-747f-4caa-9cb1-09d4acc3dab0)

***

# Width ratio
We also have the ability to place multiple elements using the width ratio. To do this, the last element in the array should be an array of ratio numbers from 0 to 1. For example:
```
game_ui.addContent([
	new LuiFlexRow().addContent([
		hello_button, second_button, third_button, [0.3, 0.6, 0.1]
	])
]);
```
![image](https://github.com/user-attachments/assets/8cff41cc-4b8f-4391-8d4c-b997220b097b)

We put our buttons in the helper element which sorts elements in a row and the last element was not an element as usual but an array of numbers **[0.3, 0.6, 0.1]** with specified ratios **30%, 60% and 10%**. After that our buttons started ignoring their specified or automatic size and instead took the width to the specified ratio.

***

# Useful notes
I would also like to note that let's say that all elements have a width of 128 pixels. This is what happens if all elements have a specified width, but the total width of the container is wider:

```
hello_button = new LuiButton({width: 128, height: 32, name: "btnHelloWorld", text: "Hello world!"});
second_button = new LuiButton({width: 128, height: 32, name: "btn2", text: "Second button"}).addEvent(LUI_EV_CLICK, function() {room_goto(rDemo)});
third_button = new LuiButton({width: 128, height: 32, name: "btn3", text: "Third button"}).addEvent(LUI_EV_CLICK, function() {room_goto(rDemo2)});

game_ui.addContent([
	new LuiFlexRow().addContent([
		hello_button, second_button, third_button
	])
]);
```

![image](https://github.com/user-attachments/assets/7b004688-bdd6-4002-8f3f-09678e441bd0)

If we make the width of any element, for example the middle one, automatic, it will stretch to fit all the remaining space:

```
hello_button = new LuiButton({width: 128, height: 32, name: "btnHelloWorld", text: "Hello world!"});
second_button = new LuiButton({height: 32, name: "btn2", text: "Second button"}).addEvent(LUI_EV_CLICK, function() {room_goto(rDemo)});
third_button = new LuiButton({width: 128, height: 32, name: "btn3", text: "Third button"}).addEvent(LUI_EV_CLICK, function() {room_goto(rDemo2)});

game_ui.addContent([
	new LuiFlexRow().addContent([
		hello_button, second_button, third_button
	])
]);
```

![image](https://github.com/user-attachments/assets/1d599523-231f-4561-b508-78d55d34961a)

***

# Conclusion
In conclusion, I can say that you can combine all of the above variants to add elements to your UI!
