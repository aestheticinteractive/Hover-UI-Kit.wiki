On this page, you'll learn how to create custom, animated, three-dimensional icons.

This tutorial shows one specific way to accomplish this, by assembling and adding components to simple "Cube" primitives. Of course, there are unlimited possibilities here -- using detailed 3D models, with complex animation paths, reacting to different values or events, and so on.

### Instructions, Part 1: Build Geometry

[![Build Geometry](Images/GettingStarted-Customize-Icon3D-Geometry.gif)](Images/GettingStarted-Customize-Icon3D-Geometry.gif)
:camera: _Building, sizing, and positioning the custom icon's geometry_

1. Complete the [**Scene Setup**](Getting-Started꞉-Scene-Setup) step.
1. Add a checkbox item to your scene. See the [**Checkbox Item**](Getting-Started꞉-Checkbox-Item) instructions for assistance.
1. Create an empty GameObject named _CustomIcon_ as a child of the item renderer object.
    1. Add five "Cube" primitives, named _Top_, _Bottom_, _Left_, _Right_, and _Center_.
    1. Apply an appropriate size and position to each of the five cubes.
1. Rotate the item object, making it face mostly upwards.
1. Select the _CustomIcon_ object.
    1. Rotate the object, making it face straight forward (negate the item's rotation).
    1. Position the object, making it float above the item's flat plane.

### Instructions, Part 2: Animate Entire Icon

[![Animate Entire Icon](Images/GettingStarted-Customize-Icon3D-AnimA.gif)](Images/GettingStarted-Customize-Icon3D-AnimA.gif)
:camera: _Adding component to dynamically animate the entire icon_

1. Add the `ScaleViaIndicator` component to the _CustomIcon_ object.
    1. Set the scale-related properties to control the scale at start, at maximum highlight progress, and at maximum selection progress.
    1. The scale will dynamically update based upon highlight and selection progress values, which are provided by the object set in the "Indicator" property.
1. Play the scene.
    1. Drag an active cursor near to the item.
    1. Notice the scale of the overall icon changing, based upon the item's highlight and selection progress.
1. Review the code of the [`ScaleViaIndicator`](../blob/master/Unity/Assets/Hover/Core/Scripts/Renderers/Helpers/ScaleViaIndicator.cs) component. 
    1. Notice its simplicity, using the indicator values to interpolate between scales.
    1. Consider ways you could expand on this to perform more complex animations.