#### NOTE: This document is out-of-date as of March 30, 2015. While many of the general concepts remain correct, several of the script names and technical details have changed. Please see [issue #21](https://github.com/aestheticinteractive/Hovercast-VR-Menu/issues/21) for details and discussion. Updated documentation is coming soon.

---
![Quick Start animation](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-QuickStart-865px.gif)

[View the full-sized animation >](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-QuickStart.gif)

---
This "Quick Start" guide shows you how to attach a simple Hovercast menu to **Leap Motion**'s hand input. The following steps match up with the animation above. You can also load the ["Quick Start" Unity scene](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Demo/Scenes).

---
**Input Provider**

1. Create a new scene with a camera at the origin.
1. Add a Leap Motion "HandController" prefab to the scene.
1. Move and reorient "HandController" for head-mounted usage.
1. Attach `HovercastLeapInputProvider` to "HandController".

**Hovercast**

1. Create a child of "HandController", named "Hovercast".
1. Attach `HovercastSetup` to "Hovercast".
1. Drag "HandController" to `HovercastSetup`'s "Input Provider" field.

**Navigation & Customization Providers**

1. Create an object named "MenuData".
1. Attach `HovercastNavProvider` to "MenuData".
1. Attach `HovercastCustomizationProvider` to "MenuData".
1. Drag "MenuData" to `HovercastSetup`'s "Navigation Provider" field.
1. Drag "MenuData" to `HovercastSetup`'s "Customization Provider" field.

**Menu Items**

1. Create a child of "MenuData" named "A".
1. Attach `HovercastNavItem` to "A".
1. Set `HovercastNavItem` fields:
 - "Label": A
 - "Type": Checkbox
 - "Value": Checked
1. Copy/paste "A" two times.
1. Rename these items to "B" and "C".
1. Set the `HovercastNavItem` fields accordingly.

**Play!**

1. Click play to start the scene.
1. Put on your head-mounted **Leap Motion** controller.
1. Bring your hands into view.
1. Interact with your new Hovercast menu!