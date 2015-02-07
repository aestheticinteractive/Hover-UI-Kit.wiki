All types of menu items extend from the [`NavItem`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/Navigation/NavItem.cs) class.

|Type | Description |
|:------------- |:------------- |
|[**Parent**](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/Navigation/NavItemParent.cs)|Navigates into a deeper menu level. Requires "child" items.|
|[**Selector**](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/Navigation/NavItemSelector.cs)|A button with no on/off state. Useful for performing actions or generating an event.|
|[**Checkbox**](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/Navigation/NavItemCheckbox.cs)|An on/off input. Toggles independently when selected.|
|[**Radio**](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/Navigation/NavItemRadio.cs)|An on/off input. Toggles on when selected, and off when any "sibling" Radio items are selected.|
|[**Sticky**](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/Navigation/NavItemSticky.cs)|A simple on/off input. Toggles on when selected, and off when released. The distance to release the selection is a fraction of the distance where the hover progress begins.|
|[**Slider**](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/Navigation/NavItemSlider.cs)|An input for selecting a value within a range. The range can be continuous, or have a number of evenly spaced snapping points. Uses a Sticky item as its handle. When the handle is selected, it follows the position of the cursor.|
