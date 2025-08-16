> LIMEUI_VERSION "2025.08.16"

# luiShowMessage
_Description:_

Show message with custom message text and button text. If you don't specify width and height, it will be set automatically based on the text size.

_Syntax:_
```gml
luiShowMessage(ui, [width], [height], [text], [button_text]);
```

_Example:_
```gml
luiShowMessage(oDemo.my_ui, 360, 140, "Login: " + oDemo.demo_login + "\n" + "Password: " + oDemo.demo_password, "Got it!");
```

_Screenshots:_
![image](https://github.com/user-attachments/assets/c95b5a4b-92f5-4853-b326-20056fea8b5d)


# luiRescale
_Description:_

Check and rescale UI size

_Syntax:_
```gml
luiRescale(ui, width, height);
```

_Example:_
```gml
luiRescale(my_ui, display_get_gui_width(), display_get_gui_height());
```


# luiNextDebugMode
_Description:_

Turn on next debug mode

_Syntax:_
```gml
luiNextDebugMode();
```


# luiToggleDebugGrid
_Description:_

Toggle debug grid

_Syntax:_
```gml
luiToggleDebugGrid();
```