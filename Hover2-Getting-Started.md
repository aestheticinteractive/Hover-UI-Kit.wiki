## Licensing

Please review the [licensing details](Hover2-Licensing) for the **Hover UI Kit** project. There are some scenarios where usage is free, some where usage requires permission, and others which require a formal/paid licensing agreement. In any case, don't hesitate to [email the developer](mailto:hover@aestheticinteractive.com) about project and usage ideas!




## Download and Import

Download the [latest release build](https://github.com/aestheticinteractive/Hover-VR-Interface-Kit/releases), including any optional modules, then import these packages into your Unity project. See details on the [Releases and Packages](Hover2-Releases-And-Packages) page (recommended).




## Scene Setup

In the following steps, you'll prepare a scene to use **Hover UI Kit**.

1. Place the [**HoverManagers** prefab](Hover2-HoverManagers-Prefab) into your scene.
1. Create an empty GameObject named _CursorRenderers_.
1. Add the `HoverCursorRenderersBuilder` component to _CursorRenderers_.
    1. Click the "Build Cursor Renderers" button.

#### Optional

- Adjust the **HoverManagers** prefab's cursor properties (in particular, to disable unwanted cursors).
- Adjust the `HoverCursorRenderersBuilder` component's properties (before clicking the "Build" button).
- Double-click _CursorRenderers_ in the Hierarchy to show all of the renderers in the Scene view.


#### Details

- The [**HoverManagers**](TODO) prefab and its components **TODO:link**
- The [**"Cursors" Interface Module**](TODO) (including the `HoverCursorRenderersBuilder` component) **TODO:link**
- See the [**GettingStarted-SceneSetup**](../tree/master/Unity/Assets/HoverDemos/Hover-v2.0/) example scene. **TODO:link**




## Checkbox Item

In the following steps, you'll use a convenient "builder" component to create a checkbox item and its renderer.

1. Complete the **Scene Setup** steps above.
1. Create an empty GameObject named _CheckboxItem_.
1. Add the `HoverItemBuilder` component to _CheckboxItem_.
    1. Change the "Item Type" property to "Checkbox".
    1. Click the "Build Item and Renderer" button.
1. Find the `HoverItemDataCheckbox` component that on _CheckboxItem_.
    1. Change the "Label" property to "Item A".
1. Adjust the _CheckboxItem_ transform to the desired position and rotation.

#### Optional

- Adjust the `HoverItemBuilder` component's "Renderer Prefab" properties. The names of the renderer prefabs include "Rect" or "Arc", which describes the shape of the graphics.
- Toggle the `HoverItemDataCheckbox` component's "Checkbox Value" property.
- Change the `HoverItem` component's "Item Type" property. The item (and possibly its renderer) will automatically update to support the selected type.

#### Details

- The [**Items**](TODO) page describes how to adjust the item's data, events, etc. **TODO:link**
- The [**Item Renderers**](TODO) page describes how to adjust the item's appearance. **TODO:link**
- See the [**GettingStarted-CheckboxAndSliderItems**](../tree/master/Unity/Assets/HoverDemos/Hover-v2.0/) example scene. **TODO:link**




## Slider Item

In the following steps, you'll use a convenient "builder" component to create a slider item and its renderer.

1. Complete the **Scene Setup** steps above.
1. Create an empty GameObject named _SliderItem_.
1. Add the `HoverItemBuilder` component to _SliderItem_.
    1. Change the "Item Type" property to "Slider".
    1. Click the "Build Item and Renderer" button.
1. Find the `HoverItemDataSlider` component that on _SliderItem_.
    1. Change the "Label" property to "Item B".
1. Adjust the _SliderItem_ transform to the desired position and rotation.

#### Optional

- Adjust the `HoverItemBuilder` component's "Renderer Prefab" properties. The names of the renderer prefabs include "Rect" or "Arc", which describes the shape of the graphics.
- Toggle the `HoverItemDataSlider` component's "Slider Range Value" property.
- Change the `HoverItem` component's "Item Type" property. The item (and possibly its renderer) will automatically update to support the selected type.

#### Details

- The [**Items**](TODO) page describes how to adjust the item's data, events, etc. **TODO:link**
- The [**Item Renderers**](TODO) page describes how to adjust the item's appearance. **TODO:link**
- See the [**GettingStarted-CheckboxAndSliderItems**](../tree/master/Unity/Assets/HoverDemos/Hover-v2.0/) example scene. **TODO:link**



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