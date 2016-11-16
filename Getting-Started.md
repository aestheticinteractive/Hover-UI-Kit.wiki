## Core Concepts

**Hover UI Kit** uses 3D [cursors](Cursors) to interact with button and slider [items](Items). Cursors typically attach to 3D points provided by [3D input devices](Input-Modules). Items react to cursors based on the distance between them, and item selection events occur when the cursor stays near to an item for a short period of time. 

There are various item types available, such as selectors, checkboxes, radio buttons, and sliders. All item types share common rules and behaviors. Of course, each type differs from the others in some way, including the data that the item maintains and the events that it exposes.

Items can be created individually or as part of a larger [interface system](Interface-Modules) (like the "Hovercast" hand menu). The item's events, behaviors, and [customizable visuals](Renderers) remain the same, regardless of the structures that contain them. 

Items can be placed anywhere in a scene, either in global space or attached to the coordinate space of some other (potentially-moving) object. Items can be positioned individually, or can be arranged automatically within a [layout](Layouts).




## Licensing

Please review the [licensing details](Licensing) for the **Hover UI Kit** project. There are some scenarios where usage is free, some where usage requires permission, and others which require a formal/paid licensing agreement. In any case, don't hesitate to [email the developer](mailto:hover@aestheticinteractive.com) about project and usage ideas!




## Download and Import

Download the [latest release build](https://github.com/aestheticinteractive/Hover-UI-Kit/releases), including any optional modules, then import these packages into your Unity project. See details on the [Releases and Packages](Releases-And-Packages) page (recommended).




## Quick Start

Click the following links to view step-by-step instructions for getting started. Each page uses an animation to visually demonstrate the performance (and result) of these instructions.

### [Scene Setup](Getting-Started꞉-Scene-Setup)
[![Scene Setup](Images/GettingStarted-SceneSetup.gif)](Getting-Started꞉-Scene-Setup)
:camera: _Adding the manager prefab and cursor renderers to a scene_

### [Checkbox Item](Getting-Started꞉-Checkbox-Item)
[![Checkbox Item](Images/GettingStarted-CheckboxItem.gif)](Getting-Started꞉-Checkbox-Item)
:camera: _Building a new checkbox item_

### [Slider Item](Getting-Started꞉-Slider-Item)
[![Slider Item](Images/GettingStarted-SliderItem.gif)](Getting-Started꞉-Slider-Item)
:camera: _Building a new slider item_

### [Play Scene](Getting-Started꞉-Play-Scene)
[![Play Scene](Images/GettingStarted-PlayScene.gif)](Getting-Started꞉-Play-Scene)
:camera: _Using cursors to interact with items (in a playing scene)_

### [Item Layouts](Getting-Started꞉-Item-Layouts)
[![Item "Rect" Layout](Images/GettingStarted-ItemLayout-Rect.gif)](Getting-Started꞉-Item-Layouts)
:camera: _Arranging items manually, within a row layout, and within a nested column layout_

### [Customize Items](Getting-Started꞉-Customize-Items)
[![Customize Items](Images/GettingStarted-Customize-ItemMaterial.gif)](Getting-Started꞉-Customize-Items)
:camera: _Setting new item renderer materials and testing them in the editor_

### [Item Labels and Icons](Getting-Started꞉-Item-Labels-and-Icons)
[![Item Labels and Icons](Images/GettingStarted-Customize-ItemLabelsAndIcons.gif)](Getting-Started꞉-Item-Labels-and-Icons)
:camera: _Modifying the default item renderer's labels and icons_

### [Item Canvas](Getting-Started꞉-Item-Canvas)
[![Item Canvas](Images/GettingStarted-Customize-ItemCanvas.gif)](Getting-Started꞉-Item-Canvas)
:camera: _Modifying the default item renderer's canvas elements_

### [Animated 3D Icons](Getting-Started꞉-Animated-3D-Icons)
[![Animate Icon Elements](Images/GettingStarted-Customize-Icon3D-AnimB.gif)](Getting-Started꞉-Animated-3D-Icons)
:camera: _Adding components to dynamically animate a 3D icon_