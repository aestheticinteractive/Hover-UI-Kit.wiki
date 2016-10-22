On this page, you'll learn how to create a slider item and its renderer.

#### Instructions

[![Slider Item](Images/GettingStarted-SliderItem.gif)](Images/GettingStarted-SliderItem.gif)
:camera: _Building a new slider item_

1. Complete the [**Scene Setup**](Hover2-Getting-Started꞉-Scene-Setup) steps.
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

- The [**Items**](Hover2-Items) page describes how to adjust the item's data, events, etc.
- The [**Renderers**](Hover2-Renderers) page describes how to adjust the item's appearance.
- See the [**GettingStarted-CheckboxAndSliderItems**](../tree/master/Unity/Assets/HoverExamples/Scenes/) example scene.