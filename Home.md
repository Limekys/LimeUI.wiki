Welcome to the LimeUI wiki!

WIKI is not over last update: 08.02.2025

Look at the sidebar --->

If you see //???// somewhere in the article or code, it means I haven't finalised that place yet.

# Where to start?

## Read [philosophy](https://github.com/Limekys/LimeUI/wiki/Philosophy)

## Download latest release
[Go to "Releases" page](https://github.com/Limekys/LimeUI/releases) and download latest local package file (.yymps) from "Assets" section

![image](https://github.com/user-attachments/assets/5dabcf71-c692-4d3d-9481-ecf044a5c11a)

## Import
Go to "Tools" > "Import Local Package"

![image](https://github.com/user-attachments/assets/6e50b000-f900-401a-93ec-7b30cd96931e)

Choose LimeUI file last version you download, then choose "Limekys" folder and press "Add", then "Import".

![image](https://github.com/user-attachments/assets/817da728-814e-4f2d-a2ec-f99316f4f27a)

If you already have LimeUI older version Game Maker ask you what to do with exists files. If you want to update LimeUI just press "Replace All" then "Import". I try to make the system so that you can replace all files without losing functionality as much as possible.

![2025_01_17_19_21_GameMaker_80q1nkk9y3](https://github.com/user-attachments/assets/4a03a8db-f5d0-4dcc-b7d9-32b77640d70f)

## Setting up
Go to "LuiSettings" script where you can change some initial settings.

Prepare your object for UI. Its can be your main controller object or separated object just for UI like you want...

Next we need the following object events: "Create", "Step", "Draw GUI" and "Clean UP".

## Create a [style](https://github.com/Limekys/LimeUI/wiki/Styles)
You can define the style either in this object or in any other object, something like "objInitialisation" if you have one, the main thing is that the style should be defined before creating your interface.

Init style just for simple example:
```
my_style = new LuiStyle()
	.setPadding(16)
	.setFonts(fDemo, fDemo)
	.setSprites(sUI_button, sUI_button)
	.setSounds(sndBasicClick);
```

## Create and render UI
In **Create** event init main UI element and set style for it:
```
game_ui = new LuiMain().setStyle(my_style);
```
In **Step** event add update for game_ui:
```
game_ui.update();
```
In **Draw GUI** event add render for game_ui:
```
game_ui.render();
```
And in **Clean Up** event add destroy event of your ui:
```
game_ui.destroy();
```
Now your UI is ready, but if you run the game, you won't see anything because we haven't added any elements on it!

## Create first element
To add your first element go to **Create** event and create [button element](https://github.com/Limekys/LimeUI/wiki/Elements#luibutton) and add it to game_ui:
```
hello_button = new LuiButton();
game_ui.addContent(hello_button);
```
Since we have not specified any dimensions or position for the button, it will be placed on the screen automatically. And since LuiMain creates an interface the same size as your game screen, the button will be stretched to its full width automatically. 

* More info about how _addContent_ works you can find [HERE](https://github.com/Limekys/LimeUI/wiki/Adding-elements)

We'll end up with something like this:

![image](https://github.com/user-attachments/assets/794fc6f2-cdf9-4eb6-a1fb-5278bc963235)

Let's add some text to it, size it and centre it.

Let's modify our code like this:
```
hello_button = new LuiButton( , , 128, 32, "btnHelloWorld", "Hello world!");
game_ui.centerContent().addContent(hello_button);
```
We don't have to write the coordinates if we want to keep them automatic, instead of empty values the LUI_AUTO macro is substituted. If you find it very "annoying" you can write LUI_AUTO yourself. Next, we specified the size of the button 128 in width and 32 in height, we also specified the unique identifier of the element "btnHelloWorld" and the text on the button "Hello world!".
After that we added a chained function centerContent() for our main element game_ui, which adds centering settings for all elements inside it. We could also add it at the very beginning after creating the UI, we could write it at the very end after the addContent function, or we could write it as a separate line at the end of the code like: game_ui.centerContent(); In general, it doesn't matter where you do it, but I prefer it this way.

We ended up with this:

![image](https://github.com/user-attachments/assets/2c5fe3b8-7f8c-478a-976c-79931f86c233)
