#### NOTE: This document is out-of-date as of March 30, 2015. While many of the general concepts remain correct, several of the script names and technical details have changed. Please see [issue #21](https://github.com/aestheticinteractive/Hovercast-VR-Menu/issues/21) for details and discussion. Updated documentation is coming soon.

---
All types of menu items extend from the [`NavItem`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/Navigation/NavItem.cs) class.

|Type | Description |
|:------------- |:------------- |
|[**Parent**](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/Navigation/NavItemParent.cs)|Navigates into a deeper menu level. Requires "child" items.|
|[**Selector**](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/Navigation/NavItemSelector.cs)|A button with no on/off state. Useful for performing actions or generating an event.|
|[**Checkbox**](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/Navigation/NavItemCheckbox.cs)|An on/off input. Toggles independently when selected.|
|[**Radio**](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/Navigation/NavItemRadio.cs)|An on/off input. Toggles on when selected, and off when any "sibling" Radio items are selected.|
|[**Sticky**](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/Navigation/NavItemSticky.cs)|A simple on/off input. Toggles on when selected, and off when released. The distance to release the selection is a fraction of the distance where the hover progress begins.|
|[**Slider**](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/Navigation/NavItemSlider.cs)|An input for selecting a value within a range. The range can be continuous, or have a number of evenly spaced snapping points. Uses a Sticky item as its handle. When the handle is selected, it follows the position of the cursor.|

---
Attaching a [`HovercastNavItem`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/Navigation/HovercastNavItem.cs) script to a Unity object provides several adjustable fields in the editor. These fields represent the menu item's initial state. Here are several examples from the Hovercast demo:

|Type|Image|
|:---|:---|
|Parent|![Parent](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-MenuData-Parent2.png)|
|Selector|![Selector](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-MenuData-Selector.png)|
|Checkbox|![Checkbox](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-MenuData-Checkbox.png)|
|Radio|![Radio](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-MenuData-Radio.png)|
|Sticky|![Sticky](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-MenuData-Sticky.png)|
|Slider|![Slider](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-MenuData-Slider.png)|
