On this page, you'll learn how to create a checkbox item and its renderer.

Please note that there are [other item types](https://github.com/aestheticinteractive/Hover-UI-Kit/wiki/Items#types) available, such as selector and radio-button items. These instructions create a checkbox item, but different item types can be created by choosing a different option during the "Item Type" step.

### Instructions

[![Checkbox Item](Images/GettingStarted-CheckboxItem.gif)](Images/GettingStarted-CheckboxItem.gif)
:camera: _Building a new checkbox item_

1. Complete the [**Scene Setup**](Getting-Started꞉-Scene-Setup) steps.
1. Create an empty GameObject named _CheckboxItem_.
1. Add the `HoverItemBuilder` component to _CheckboxItem_.
    1. Change the "Item Type" property to "Checkbox". Note the other item types in this drop-down list.
    1. Click the "Build Item and Renderer" button.
1. Find the `HoverItemDataCheckbox` component that on _CheckboxItem_.
    1. Change the "Label" property to "Item A".
1. Adjust the _CheckboxItem_ transform to the desired position and rotation.

### Optional

- Adjust the `HoverItemBuilder` component's "Renderer Prefab" properties. The names of the renderer prefabs include "Rect" or "Arc", which describes the shape of the graphics.
- Toggle the `HoverItemDataCheckbox` component's "Checkbox Value" property.
- Change the `HoverItem` component's "Item Type" property. The item (and possibly its renderer) will automatically update to support the selected type.

### Details

- The [**Items**](Items) page describes how to adjust the item's data, events, etc.
- The [**Renderers**](Renderers) page describes how to adjust the item's appearance.
- See the [**GettingStarted-CheckboxAndSliderItems**](../tree/master/Unity/Assets/HoverExamples/Scenes/) example scene.