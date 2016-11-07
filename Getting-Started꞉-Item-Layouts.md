On this page, you'll learn how to automatically arrange items via layouts.

### Instructions

[![Item "Rect" Layout](Images/GettingStarted-ItemLayout-Rect.gif)](Images/GettingStarted-ItemLayout-Rect.gif)
:camera: _Arranging items manually, within a row layout, and within a nested column layout_

Please note: the following instructions do not exactly match the animation. Most of the following steps can be performed in a different order. For example, you can configure a layout's settings before adding any items into it.

1. Complete the [**Scene Setup**](Getting-Started꞉-Scene-Setup) step.
1. Add some items to your scene. See the [**Checkbox Item**](Getting-Started꞉-Checkbox-Item) or [**Slider Item**](Getting-Started꞉-Slider-Item) instructions for assistance.
1. To position an item individually, move or rotate its transform to the desired position.
1. Create an empty GameObject named _RowLayout_.
1. Attach the `HoverLayoutRectRow` component to _RowLayout_.
1. Drag item objects to become children of _RowLayout_.
    1. Attach the `HoverShapeRect` component to each item. The layout cannot find or adjust an item until it has the shape component attached.
1. Select the _RowLayout_ object.
    1. Move or rotate its transform to the desired position.
    1. Set the `HoverLayoutRectRow` properties for the desired size and padding.
1. Select, then duplicate, the _RowLayout_ object (using "Edit > Duplicate" or "Ctrl+D" in Unity). This also duplicates the object's children (in this case, creating additional items in the scene).
    1. Move it to become a child of the original _RowLayout_ object. Note that the child index (within the list of elements within the row) determines the element's position within the layout.
    1. Rename the duplicated layout to _ColumnLayout_.
    1. Set the `HoverLayoutRectRow` "Arrangement" property to "Top To Bottom".
1. Attach the _HoverLayoutRectRelativeSizer_ component to _ColumnLayout_.
    1. Set the "Relative Size X" property to control the amount of horizontal space it consumes within the parent row layout.