## Licensing

Please review the [licensing details](Hover2-Licensing) for the **Hover UI Kit** project. There are some scenarios where usage is free, some where usage requires permission, and others which require a formal/paid licensing agreement. In any case, don't hesitate to [email the developer](mailto:hover@aestheticinteractive.com) about project and usage ideas!




## Download and Import

Download the [latest release build](https://github.com/aestheticinteractive/Hover-VR-Interface-Kit/releases), including any optional modules, then import these packages into your Unity project. See details on the [Releases and Packages](Hover2-Releases-And-Packages) page (recommended).




## Quick Start

#### Scene Setup

[![Scene Setup](Images/GettingStarted-SceneSetup.gif)](Hover2-Getting-Started꞉-Scene-Setup)

:mortar_board: ["Scene Setup" instructions](Hover2-Getting-Started꞉-Scene-Setup)

#### Checkbox Item

[![Checkbox Item](Images/GettingStarted-CheckboxItem.gif)](Hover2-Getting-Started꞉-Checkbox-Item)

:mortar_board: ["Checkbox Item" instructions](Hover2-Getting-Started꞉-Checkbox-Item)

#### Slider Item

[![Slider Item](Images/GettingStarted-SliderItem.gif)](Hover2-Getting-Started꞉-Slider-Item)

:mortar_board: ["Slider Item" instructions](Hover2-Getting-Started꞉-Slider-Item)




## Play Scene

In the following steps, you'll interact with items by manually moving a cursor via its transforms. This is useful for simulating the use of a 3D input device, like the Leap Motion Controller.

1. Complete the **Checkbox Item** and **Slider Item** steps above.
1. Set the _CheckboxItem_ and _SliderItem_ transform positions so that they are at least 0.2 units in front of the cursors, and roughly 0.2 units above them. The goal here is to avoid immediate interactions (upon hitting play) between the items and the cursors.
1. Hit "play" in Unity.
1. Select the _HoverManagers/Cursors/LeftHand/LeftIndex_ object via the Unity inspector.
1. Move _LeftIndex_ (via transform) near to _CheckboxItem_.
    1. As the cursor approaches, notice _CheckboxItem_ fill up with its "highlight" color.
    1. Once the "highlight" reaches 100%, notice _CheckboxItem_ rapidly fill up with its "selection" color.
    1. Once the "selection" color reaches 100%, notice that _CheckboxItem_ toggles to a new checkbox value, and glows briefly with its "flash" color.
1. Move _LeftIndex_ (via transform) near to the "handle" part of _SliderItem_.
    1. Once the "handle" part flashes, it stays "sticky-selected".
    1. As you move the cursor along the slider track, notice how the handle follows the slider, and the slider's value (and label) changes based upon its position.
    1. As you move the cursor away from the handle, notice how the _CheckboxItem_'s "selection" color retreats.
    1. Once the "selection" color reaches 0%, the "sticky-selection" is released.
1. Select the _HoverManagers/Cursors/Look_ object via the Unity inspector.
1. Move and rotate _Look_ (via transform). Note that _Look_ is configured to be a "raycast" cursor.
    1. As the _Look_ transform changes, notice how its ray does (or doesn't) collide with an item.
    1. Notice how the items behave as if the cursor is placed at the collision point between the item and the cursor's ray.