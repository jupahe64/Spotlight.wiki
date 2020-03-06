# Table of Contents
1. [Opening a Level](#opening-a-level)
    - [Via File Explorer](#via-file-explorer)
    - [Via the Level Selector](#via-the-level-selector)
2. [Editor Controls and Menus](#editor-controls-and-menus)
    - [3D View](#3d-view)
        - [Moving Your View](#moving-your-view)
        - Object Mode
        - Linking Mode
    - Object List
    - Properties Area
3. Saving



# Opening a Level
If you want to do any editing, you're going to need to open the level first.<br/>There are two ways to do this: With the [File Explorer](#via-file-explorer), or the [Level Selector](#via-the-level-selector).
## Via File Explorer
File > Open (Keyboard Shortcut: [CTRL]+[O]) will give you a file selector which you will use to choose which file from the StageData folder you want to open. Pick a file from there and Spotlight will load the level. Certain levels may take some time to load (Like the Worldmap), but don't worry, Loadin G. Bar will accompany you through your wait.
## Via the Level Selector
File > Open With Selector will give you a Level Selector. It looks like this:<br/>
![image](https://user-images.githubusercontent.com/44330283/76051332-484f4180-5f1f-11ea-9009-4b555b73790b.png)<br/>
Basically, the way this works, is it tells you the world, and the name of the stage. For example, Super Bell Hill (W1-1) is `EnterCatMarioStage`. This list displays the levels in the in-game Numerical order...mostly. The extra stages (Example: W1-Castle) aren't in any particular order. Double click on an entry (Or single click and then click "Select") to load that level. It's worth noting that the files it loads from this menu are from your 3D World file directory (The one inside [Spotlight Settings](./spotlight-settings)).<br/>

***

# Editor Controls and Menus
![image](https://user-images.githubusercontent.com/44330283/76053105-f3acc600-5f20-11ea-902e-5cb17ebbe22f.png)<br/>
This is what the editor looks like with Super Bell Hill (`EnterCatMarioStage`) loaded. The **right** is the 3D View, while the **upper left** is the Object List and the **lower left** being the Properties Area.
## 3D View
![image](https://user-images.githubusercontent.com/44330283/76053315-a1b87000-5f21-11ea-90c4-302a89fe9f64.png)<br/>
The 3D View is the main part of Spotlight, as it's where you position objects in the level. It has two modes: **Object Mode** and **Linking Mode**. We'll get to those in a bit, first lets go over the controls.
### Moving Your View
You can move your view using the mouse. Right click & drag to rotate the camera, Left click & drag to pan the camera<br/>
![Spotlight-MouseMovement](https://user-images.githubusercontent.com/44330283/76053890-91a19000-5f23-11ea-979c-a34a8e580284.gif)<br/>
Zoom in and out by using the Scrollwheel. While zooming, Spotlight will zoom towards where the mouse is, so keep that in-mind.<br/>![Spotlight-MouseMovement2](https://user-images.githubusercontent.com/44330283/76054045-2c01d380-5f24-11ea-8263-3505ad8aede6.gif)<br/>Select an object by hovering your mouse over the object and then Left Clicking. This will highlight the object and fill out the Properties Area (The **lower left** section of the window). Click the object again to deselect it.
<br/>![Spotlight-SelectObject](https://user-images.githubusercontent.com/44330283/76054187-b21e1a00-5f24-11ea-93cb-21b088f2eaae.gif)<br/>
