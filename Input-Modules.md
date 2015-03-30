#### NOTE: This document is out-of-date as of March 30, 2015. While many of the general concepts remain correct, several of the script names and technical details have changed. Please see [issue #21](https://github.com/aestheticinteractive/Hovercast-VR-Menu/issues/21) for details and discussion. Updated documentation is coming soon.

---
Hovercast is built in a way that can support a variety of 3D input methods and VR/AR headsets. Support for different input, in particular, is introduced via [input modules](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Devices). These modules must implement Hovercast's various [input interfaces](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Core/Input).

---
Each input module has its own "Provider" script. This script must be attached to the correct Unity object in the scene. For example, the [`HovercastLeapInputProvider`](hhttps://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Devices/Leap/HovercastLeapInputProvider.cs) script must be attached to the Leap Motion "HandController" object.

Once the input module is setup, drag this object (the one with the "provider" script attached to it) into the `HovercastSetup` script's "Input Provider" field. The [Getting Started](https://github.com/aestheticinteractive/Hovercast-VR-Menu/wiki/Getting-Started) document provides instructions for a `Leap` input module scenario.

---
_The following sections describe the input modules that are currently available._

---
### Leap

[See the `Leap` module source code >](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Devices/Leap)

- **Menu:**
 - Controlled by Leap Motion hand data (either the left or right hand).
 - Appears when the menu hand has a "palm toward eyes" orientation.
- **Cursor:**
 - Controlled by Leap Motion hand data (opposite of the menu hand).
 - Aappears at the fingertip position of the index finger (by default; customizable).
- **Usage:**
 - Does not require a VR headset.
 - Move the cursor toward the menu items, or move the menu hand toward the cursor, or both.
- **Example Scenes:**
 - [`HovercastDemo-QuickStart.unity`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Demo/Scenes)
 - [`HovercastDemo-LeapVR.unity`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Demo/Scenes)
 - [`HovercastDemo-LeapOnly-HeadMount.unity`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Demo/Scenes)
 - [`HovercastDemo-LeapOnly-TableMount.unity`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Demo/Scenes)

---
### LeapLook

[See the `LeapLook` module source code >](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Devices/LeapLook)

- **Menu:**
 - Controlled Leap Motion hand data (either the left or right hand).
 - The menu appears when the menu hand has a "palm toward eyes" orientation.
- **Cursor:**
 - Controlled by the "look" orientation of any VR headset (using its `Transform` data).
 - Appears near the center of your vision.
 - Optionally, can be pushed horizontally _away_ from the menu hand to provide more room for the menu to move without causing selections.
- **Usage:**
 - Look at the menu items, or move the menu hand toward the look-based cursor, or both.
- **Example Scenes:**
 - [`HovercastDemo-LeapLookVR.unity`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Demo/Scenes)

---
### Test

[See the `Test` module source code >](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Devices/Test)

![Test Input animation](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-TestInput-865px.gif)

- **Menu:**
 - Controlled by the `Transform` data of a Unity object.
 - Change the "SideLeft/Menu" object's position and rotation to control the menu.
 - Change the "SideLeft/Menu" object's "Navigate Back Strength" to `1`, then `0`, to return to the active menu's parent level.
- **Cursor:**
 - Controlled by the `Transform` data of a Unity object.
 - Change the "SideRight/Cursor" object's position to control the cursor.
- **Usage:**
 - Create a Unity object hierarchy (with correct object names) as shown in the example scene.
 - Useful for testing menu items and interactions without use of a 3D input device.
 - Animate the various object `Transform`s to repeatedly test specific scenarios. For example, animate the cursor object's position so that it selects an item, then moves a slider.
- **Example Scenes:**
 - [`HovercastDemo-Test.unity`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Demo/Scenes)