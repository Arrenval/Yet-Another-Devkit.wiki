# Yet Another Shape (WIP)
Yet Another Body’s model framework comes with a lot of sizes and options. While not everyone is officially used or supported, the extra sizes are there for those who want to use them. Do keep in mind that some of them aren’t meant to be used in YAB+ releases but meant for aid in porting from other bodies. Here is an overview over the shapes available in the devkit and their description:


## Overview
The overview panel has several submenus you can select at the top right. Below is an explanation of each of them.

[image]

### Body
An overview of the body and toggles for the various shapes. Each category contains the available options for the various body slots. The two buttons in the header control visibility of the respective collection and a switch to controlling the mannequin instead.

The _Chest_ category contains several sliders to control the breast shape as well as presets for the current official shapes. 

_Hands/Feet_ share a category and will have less options for the mannequin. Visibility toggles are found within. _Feet_ also contains heel sliders similar to the _Chest_ category

The bottom category contains the toggles for the YAS/Yiggle bones.



### Shape Keys
This second menu contains a more detailed overview of the shape keys on the body, this is where you’ll see any custom shape keys you might add as well as some for other uses. The devkit is not designed around working in this menu, and most of the existing values are controlled by the previous one. It works nicely as a quick menu in edit mode to select which shape key to work on.

[image]

The view toggle defaults to active which will show you the shape keys of the currently selected object. You can change it to _Collection_ which defaults to the controller mesh in your current collection.



### Settings
This menu contains a toggle _Triangulation_. Triangulation is on by default, but while animations are playing it will be turned off for better framerates.

[image]

_Triangulate_ modifiers can drastically reduce performance the more meshes with it are visible. Turn it off in this menu to increase performance, remember to enable it again before export. _Link Triangulation_ will make it so that any modifier you add will also be linked to this global toggle.

_Reset Export_ is used to reset the **Export** UI if it freezes after an error.

_Delete Unused Data_ is a native blender operator that removes any unused files from the blend file.

_Reload Scripts_ can be used to reload any addon you have loaded. This reloads **all** scripts, not just the ones relevant to the devkit. This should rarely be used as it could cause errors with loaded addons. Before trying this, try enabling/disabling addons in Blender’s addon menu instead.


## Outfit Studio
This panel is only available if you have installed [Yet Another Addon](https://github.com/Arrenval/Yet-Another-Addon) - please see the [Yet Another Addon wiki](https://github.com/Arrenval/Yet-Another-Addon/wiki) for info.

## File Manager
This panel is only available if you have installed [Yet Another Addon](https://github.com/Arrenval/Yet-Another-Addon) - please see the [Yet Another Addon wiki](https://github.com/Arrenval/Yet-Another-Addon/wiki) for info.