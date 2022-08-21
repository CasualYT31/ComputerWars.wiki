This page documents the interface—registered by the `gui` class—between the engine and the scripts. All of the below functions and methods are only accessible within the scripts, and not within the C++ engine code.

# Control Names
Each control/widget is identified using a string with the form: `MenuName.[ContainerName.etc.]WidgetName`. If a control name is ever given that is just `WidgetName`, then the currently displayed menu will be assumed (e.g. `MenuName.WidgetName`). If a widget is in a container, within another container, within a menu, its full widget name would be `MenuName.Container1Name.Container2Name.WidgetName`. If a widget is within a container, its full name must always be specified.

# Global Functions
These are functions that can be called at any time within the scripts and are not associated with an object type.

## `setBackground()`
This function changes a menu's background. The first function removes the background. The second function sets the background to a sprite. The third function sets the background to a solid colour.
### Declaration
```
void setBackground(const string& in)
void setBackground(const string& in, const string& in, const string& in)
void setBackground(const uint, const uint, const uint, const uint, const string& in)
```
### First Function's Parameters
1. The name of the menu to remove the background from. If a blank string is given, whatever menu is currently set is chosen.
### Second Function's Parameters
1. The name of the sprite sheet containing the sprite to draw.
2. The name of the sprite to draw.
3. The name of the menu whose background will be updated. If a blank string is given, whatever menu is currently set is chosen.
### Third Function's Parameters
1. R.
2. G.
3. B.
4. A.
5. The name of the menu whose background will be updated. If a blank string is given, whatever menu is currently set is chosen.

## `setGUI()`
This function changes the currently displayed menu.
### Declaration
```
void setGUI(const string& in)
```
### Parameters
1. The name of the menu to switch to, as defined within the JSON script passed to `gui`'s `load()` method.

# BitmapButton Functions
Global functions related to the bitmap button control.

## `addBitmapButton()`
This function creates a new bitmap button and adds it to a menu/container.
### Declaration
```
void addBitmapButton(const string& in, const float x, const float y, const float w, const float h)
```
### Parameters
1. The name of the bitmap button. Can be a full name, in which case the bitmap button will be added to the specified menu. If a menu isn't specified, the currently displayed menu will be assumed.
2. The X coordinate of the new bitmap button relative to the container it is within.
3. The Y coordinate of the new bitmap button relative to the container it is within.
4. The width of the new bitmap button.
5. The height of the new bitmap button.

## `setBitmapButtonSprite()`
This function assigns a new sprite to display on a bitmap button.
### Declaration
```
void setBitmapButtonSprite(const string& in, const string& in)
```
### Parameters
1. The name of the bitmap button.
2. The key of the sprite to display. Currently, only sprites from the `icon` spritesheet are supported.

## `setBitmapButtonText()`
This function updates the text displayed on a bitmap button.
### Declaration
```
void setBitmapButtonText(const string& in, const string& in)
```
### Parameters
1. The name of the bitmap button.
2. The text to display on the bitmap button.

# ListBox Functions
Global functions related to the listbox control.

## `addListBox()`
This function creates a new listbox and adds it to a menu/container.
### Declaration
```
void addListBox(const string& in, const float x, const float y, const float w, const float h)
```
### Parameters
1. The name of the listbox. Can be a full name, in which case the listbox will be added to the specified menu. If a menu isn't specified, the currently displayed menu will be assumed.
2. The X coordinate of the new listbox relative to the container it is within.
3. The Y coordinate of the new listbox relative to the container it is within.
4. The width of the new listbox.
5. The height of the new listbox.

## `addListBoxItem()`
This function creates a new item and adds it to a listbox.
### Declaration
```
void addListBoxItem(const string& in, const string& in)
```
### Parameters
1. The name of the listbox.
2. The text of the new item to append to the list.

## `getListBoxSelectedItem()`
This function gets the text of the currently selected item from a listbox.
### Declaration
```
string getListBoxSelectedItem(const string& in)
```
### Parameters
1. The name of the listbox.
### Returns
The **translated** text of the item that is currently selected.

# Vertical Layout Functions
Global functions related to the vertical layout container. This container will automatically resize and reposition the widgets within it.

## `addVerticalLayout()`
This function creates a new listbox and adds it to a menu/container. It accepts string parameters, which represent expressions. Read [this article](https://tgui.eu/tutorials/0.9/layouts/) for more information.
### Declaration
```
void addVerticalLayout(const string& in, const string& in, const string& in, const string& in, const string& in)
```
### Parameters
1. The name of the vertical layout. Can be a full name, in which case the container will be added to the specified menu. If a menu isn't specified, the currently displayed menu will be assumed.
2. The X coordinate of the new vertical layout.
3. The Y coordinate of the new vertical layout.
4. The width of the new vertical layout.
5. The height of the new vertical layout.