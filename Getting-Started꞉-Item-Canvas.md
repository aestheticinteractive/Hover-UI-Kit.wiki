On this page, you'll learn how to customize the default item renderer's canvas by adjusting the sizes and positions of its elements.

### Instructions

[![Customize Item Canvas](Images/GettingStarted-Customize-ItemCanvas.gif)](Images/GettingStarted-Customize-ItemCanvas.gif)
:camera: _Modifying the default item renderer's canvas elements_

1. Complete the [**Scene Setup**](Getting-Started꞉-Scene-Setup) step.
1. Add an item to your scene. See the [**Checkbox Item**](Getting-Started꞉-Checkbox-Item) or [**Slider Item**](Getting-Started꞉-Slider-Item) instructions for assistance.
1. Find the `HoverCanvas` component of the renderer's _Canvas_ object.
    1. Set "Alignment" to control the position of the label and icons. For all options (except "Custom") the label position automatically compensates for the size of the icon. Some options keep the label near to the icon, while others push them to opposing sides.
    1. Set "Icon Size" to control the size of the icons. For all options (except "Custom") the icon size is determined relative to the label's font size.
    1. Set "Alignment" to the "Custom" option to enable manual positioning of the label and icons. With this option 
selected, the `HoverCanvas` component no longer sets these positions automatically.
    1. Set "Icon Size" to the "Custom" option to enable manual sizing of the icons. With this option selected, the `HoverCanvas` component no longer sets these sizes automatically.
1. Find the `HoverItemData`-based component (like `HoverItemDataCheckbox`) of the item object. Regardless of the sizes and positions used by the canvas element, the renderer still uses this data as expected. For example:
    1. Set "Label" to some value, and watch how the renderer's text label updates.
    1. Set the "Value" property (like "Checkbox Value") to see how the icons update.




### Related Assets

This tutorial uses the [`GettingStarted-Customize-ItemCanvas`](https://github.com/aestheticinteractive/Hover-UI-Kit/tree/master/Unity/Assets/HoverDemos/Examples/Scenes) scene, from the "HoverDemos" folder.