#### NOTE: This document is out-of-date as of March 30, 2015. While many of the general concepts remain correct, several of the script names and technical details have changed. Please see [issue #21](https://github.com/aestheticinteractive/Hovercast-VR-Menu/issues/21) for details and discussion. Updated documentation is coming soon.

---
All item types extend from the [`BaseItem`](../blob/master/Core/Solution/Hover.Common/Items/BaseItem.cs) class.

|Type | Description |
|:------------- |:------------- |
|[**Parent**](../blob/master/Core/Solution/Hover.Common/Items/Types/ParentItem.cs)|Navigates into a deeper menu level. Requires "child" items.|
|[**Selector**](../blob/master/Core/Solution/Hover.Common/Items/Types/SelectorItem.cs)|A button with no on/off state. Useful for performing actions or generating an event.|
|[**Checkbox**](../blob/master/Core/Solution/Hover.Common/Items/Types/CheckboxItem.cs)|An on/off input. Toggles independently when selected.|
|[**Radio**](../blob/master/Core/Solution/Hover.Common/Items/Types/RadioItem.cs)|An on/off input. Toggles on when selected, and off when any "sibling" Radio items are selected.|
|[**Sticky**](../blob/master/Core/Solution/Hover.Common/Items/Types/StickyItem.cs)|A simple on/off input. Toggles on when selected, and off when released. The distance to release the selection is a fraction of the distance where the hover progress begins.|
|[**Slider**](../blob/master/Core/Solution/Hover.Common/Items/Types/SliderItem.cs)|An input for selecting a value within a range. The range can be continuous, or have a number of evenly spaced snapping points. Uses a Sticky item as its handle. When the handle is selected, it follows the position of the cursor.|

---
Attaching the [`HovercastItem`](../blob/master/Core/Solution/Hover.Cast/Items/HovercastItem.cs) script to a GameObject makes several item-related properties available. These properties represent the item's initial state -- after the application starts, use item classes above to make changes via code.

Here are several examples from the Hovercast demo:

|Type|Image|
|:---|:---|
|Parent|![Parent](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-MenuData-Parent2.png)|
|Selector|![Selector](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-MenuData-Selector.png)|
|Checkbox|![Checkbox](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-MenuData-Checkbox.png)|
|Radio|![Radio](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-MenuData-Radio.png)|
|Sticky|![Sticky](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-MenuData-Sticky.png)|
|Slider|![Slider](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-MenuData-Slider.png)|
