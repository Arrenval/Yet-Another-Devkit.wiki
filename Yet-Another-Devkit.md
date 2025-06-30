# Yet Another Devkit
_Remember to allow script execution when opening the devkit. I would advise against allowing it unconditionally. Always verify that you have downloaded .blend files with scripts from a trusted source before running them._

This guide is currently for the testing version of the devkit found in the [#wip](https://discord.com/channels/1008790440708931776/1012576400236085308) channel of [my discord server](https://discord.gg/qEKqwYGsnr).



## Before You Begin
**_Blender v4.2.1+ is required_**

_It is highly recommended that you install [Yet Another Addon](https://github.com/Arrenval/Yet-Another-Addon) for extra functionality._

The devkit comes with its own built in scripts and Blender UI Panel for interacting with the body models. The modules found in the [Addon](https://github.com/Arrenval/Yet-Another-Addon) are supposed to handle most edge cases and are there so that you can freely work within the devkit without having to worry too much about the technical details. However, there are a few expectations to your workflow while using the devkit:
* You are supposed to work within the specific collections that are already setup in the scene.
  * If you are working on a top, you should have your files in the Chest collection.
  * Do not rename or change the collections that already exist in the devkit. 
  * You are free to add **new** collections anywhere.
* Use the **exporter** found in my [Addon](https://github.com/Arrenval/Yet-Another-Addon), not Blender’s default ones.
* Use the skeleton provided with the devkit. See _**Import**_ for how to quickly fix any imported files.
* Do not **delete** any of the controller meshes. They are used as controllers and reference objects for a lot of devkit functionality. You are free to **rename** or **hide** them. These are the controller meshes you should not delete:
  * Torso 0.1
  * Waist 0.0
  * Hands 0.0
  * Feet 0.0

* Most will probably be surprised to see the UI, not including the custom panels, is different from the standard Blender one. This is due to Blender loading layouts that are saved in the .blend file. To stop this feature do the following:
  * In the top left taskbar go to **Edit > Preferences**.
  * In Blender Preferences select **Save & Load** and under **Blend Files** untick **Load UI**.



## Addon
To make updating the various features easier as well as enabling any features outside of the devkit, it has a sister addon affectionately named _Yet Another Addon_ that is semi-mandatory/highly recommended.

_**[Add a section on installing the addon from git here pls stinki]**_

## Collections
Here is a quick summary of everything contained in the devkit and the collections.

### Skeleton
This contains the skeleton to be used with your mods. It comes with several animations controlled via the devkit’s menus or blender’s animation playback

### Chest
This contains the torso meshes. Use the table below when setting attributes and importing into TexTools. The nipple piercings are in their own collection and will toggle depending on the chest size that is active. The controller mesh is the Torso part.

|  Part  |  Chest  |
| :----: | :-----: |
|   0.0  |  Neck   |
|   0.1  |  Torso  |
|   0.2  |  Elbows |
|   0.3  |  Wrists |

The piercings use the following material:

**/mt_c0201b0001_piercings.mtrl**


### Legs
This contains the leg meshes. Use the table below when setting attributes and importing into TexTools. Pubes are in their own collection and include the regular pubes and Better Pube Framework.

|  Part  |  Chest  |
| :----: | :-----: |
|   0.0  |  Waist  |
|   0.1  |  Knees  |
|   0.2  |  Shins  |


### Hands
This contains the hand mesh as well as separate collections for Clawsies and Nails. The regular Nails are supposed to be exported all together and used alongside metadata attributes to toggle the practical nails.

The nails and claws use the following material:

**/mt_c0201b0001_yafinger.mtrl**

**/mt_c0201b0001_clawsies.mtrl**

A mesh devkit for the nails can be found in the [Resources](https://github.com/Arrenval/Yet-Another-Devkit/wiki/Yet-Another-Devkit#resources) collection.


### Feet
This contains the feet mesh as well as collections for the Clawsies and Nails.

The nails and claws use the following material:

**/mt_c0201b0001_yatoe.mtrl**

**/mt_c0201b0001_clawsies.mtrl**

A mesh devkit for the nails can be found in the [Resources](https://github.com/Arrenval/Yet-Another-Devkit/wiki/Yet-Another-Devkit#resources) collection.


### Mannequin
The mannequin should be the source of any weight transfers, shrinkwrap or surface deform that go across several body parts. Due to all the modifiers on it, you might notice a performance decrease in the devkit while this collection is active.


### Resources
This collection contains several other collections that either make the devkit work properly, or resources you can use. The Data Sources collection is very resource intensive to have active. Unless you are actively using objects in this folder, you can leave it disabled. During **Export**, the devkit will temporarily enable the appropriate collections.


**Controller:**  This is a main controller mesh that toggles UV Transfers, triangulation in the devkit and YAS weights. It is controlled via the devkit’s custom UI.

**Data Sources:**  This collection contains various files used to give the devkit models the correct UVs and weights. Because this collection is very resource intensive, you can leave it disabled. Exporting will temporarily enable it so everything exports correctly.

**Connectors:**  These are not needed for general modding, but are used to replace the game’s vanilla connectors. These are specific models not tied to any gear.

**Gear:**  This contains various vanilla gear like long gloves and thighboots that you can use to verify that your gear properly fits the game’s proportions. The thighboots contain shape keys for vanilla and YAB sizes.

**Other:**  Pose skeleton can be used with plugins that allow you to load pose files from various posing tools.Nail Kit can be used in Substance Painter to paint designs for all the available shapes.


***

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
