On this page, you'll learn how to customize an item's label and icons by changing colors and materials.

### Instructions

[![Customize Item Label And Icons](Images/GettingStarted-Customize-ItemLabelsAndIcons.gif)](Images/GettingStarted-Customize-ItemLabelsAndIcons.gif)
:camera: _Modifying an item's label and icons_

1. Complete the [**Scene Setup**](Getting-Started꞉-Scene-Setup) step.
1. Add an item to your scene. See the [**Checkbox Item**](Getting-Started꞉-Checkbox-Item) or [**Slider Item**](Getting-Started꞉-Slider-Item) instructions for assistance.
1. Find the `Text` component of the item renderer's _Label_ object.
    1. Set "Font Size" to control the size of the text. This can also affect the size of the icon.
    1. Set "Color" to control the color of the text.
1. Find the `RawImage` component of the item renderer's _IconOuter_ or _IconInner_ objects.
    1. Set "Color" to control the color of the icon.
    1. Set the "Material" to change the icon graphic. For the item renderers that **Hover UI Kit** provides, this material's texture must follow the conventions of the [`StandardIconsTexture`](https://github.com/aestheticinteractive/Hover-UI-Kit/blob/master/Unity/Assets/Hover/Core/Resources/Textures/StandardIconsTexture.png) texture.