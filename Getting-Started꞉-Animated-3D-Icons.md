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
:camera: _Adding a component to dynamically animate the entire icon_

1. Add the `ScaleViaIndicator` component to the _CustomIcon_ object.
    1. Set the scale-related properties to control the scale at start, at maximum highlight progress, and at maximum selection progress.
    1. The scale will dynamically update based upon highlight and selection progress values, which are provided by the object set in the "Indicator" property.
1. Play the scene.
    1. Drag an active cursor near to the item.
    1. Notice how the icon scale animates based upon the item's highlight and selection progress.
1. Review the code of the [`ScaleViaIndicator`](../blob/master/Unity/Assets/Hover/Core/Scripts/Renderers/Helpers/ScaleViaIndicator.cs) component. 
    1. Notice its simplicity, using the indicator values to interpolate between scales.
    1. Consider ways you could expand on this to perform more complex animations.

### Instructions, Part 3: Animate Icon Elements

[![Animate Icon Elements](Images/GettingStarted-Customize-Icon3D-AnimB.gif)](Images/GettingStarted-Customize-Icon3D-AnimB.gif)
:camera: _Adding components to dynamically animate the icon's internal elements_

1. Add the `ScaleViaIndicator` component to all child objects of the _CustomIcon_ object.
    1. Set the scale-related properties to control the scale at start, at maximum highlight progress, and at maximum selection progress.
    1. Note the different settings used for the _Center_ object compared to the others.
1. Play the scene.
    1. Drag an active cursor near to the item.
    1. Notice how the icon elements' scale is animated based upon the item's highlight and selection progress.
1. Stop the scene.
1. Add the `ColorViaIndicator` component to all child objects of the _CustomIcon_ object.
    1. Optionally, change the color settings for each object.
1. Add the `ShowViaItemBoolValue` component to the _Center_ object.
1. Play the scene.
    1. Drag an active cursor near to the item.
    1. Notice how the icon elements' color is animated based upon the item's highlight and selection progress.
    1. Notice how the _Center_ object's visibility matches the checkbox item's boolean value (its toggled/untoggled state).
1. Review the code of the [`ColorViaIndicator`](../blob/master/Unity/Assets/Hover/Core/Scripts/Renderers/Helpers/ColorViaIndicator.cs) and [`ShowViaItemBoolValue`](../blob/master/Unity/Assets/Hover/Core/Scripts/Renderers/Helpers/ShowViaItemBoolValue.cs) components.
    1. Notice its simplicity of the code in these components.
    1. Consider ways you could expand on this to perform more complex animations.

### Related Assets

This tutorial uses the [`GettingStarted-Customize-ItemIcon3D`](https://github.com/aestheticinteractive/Hover-UI-Kit/tree/master/Unity/Assets/HoverDemos/Examples/Scenes) scene, from the "HoverDemos" folder. The sections above include links for the components used in this tutorial.