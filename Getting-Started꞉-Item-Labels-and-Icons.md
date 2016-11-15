On this page, you'll learn how to customize the default item renderer's labels and icons by changing its colors and materials.

### Instructions

[![Customize Item Label And Icons](Images/GettingStarted-Customize-ItemLabelsAndIcons.gif)](Images/GettingStarted-Customize-ItemLabelsAndIcons.gif)
:camera: _Modifying the default item renderer's labels and icons_

1. Complete the [**Scene Setup**](Getting-Started꞉-Scene-Setup) step.
1. Add an item to your scene. See the [**Checkbox Item**](Getting-Started꞉-Checkbox-Item) or [**Slider Item**](Getting-Started꞉-Slider-Item) instructions for assistance.
1. Find the `Text` component of the renderer's _Label_ object.
    1. Set "Font Size" to control the size of the text. This can also affect the size of the icon.
    1. Set "Color" to control the color of the text.
1. Find the `RawImage` component of the renderer's _IconOuter_ or _IconInner_ objects.
    1. Set "Color" to control the color of the icon.
    1. Set the "Material" to change the icon graphic. For the default item renderer, the material's texture must follow the conventions of the [`StandardIconsTexture`](https://github.com/aestheticinteractive/Hover-UI-Kit/blob/master/Unity/Assets/Hover/Core/Resources/Textures/StandardIconsTexture.png) texture.




### Related Assets

This tutorial uses the [`GettingStarted-Customize-ItemCanvas`](https://github.com/aestheticinteractive/Hover-UI-Kit/tree/master/Unity/Assets/HoverDemos/Examples/Scenes) scene, from the "HoverDemos" folder. In the animation, the `ScanlineIconsMaterial` uses the [`ScanlineIconsTexture`](https://github.com/aestheticinteractive/Hover-UI-Kit/blob/master/Unity/Assets/HoverDemos/Examples/Textures/ScanlineIconsTexture.png) texture.