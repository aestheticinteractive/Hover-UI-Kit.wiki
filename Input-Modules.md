Hovercast is built in a way that can support a variety of 3D input methods and VR/AR headsets. Support for different input, in particular, is introduced via [input modules](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Devices). These modules must implement Hovercast's various [input interfaces](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Core/Input).

This page describes the input modules that are currently available.


---
### Leap

[See the `Leap` module source code >](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Devices/Leap)

- **Menu:** controlled by Leap Motion hand data (either the left or right hand).
- **Cursor:** controlled by Leap Motion hand data (opposite of the menu hand).
- **Usage:**
 - Does not require a VR headset.
 - The menu appears when the menu hand has a "palm toward eyes" orientation.
 - You can move your cursor finger toward the menu items to select them, or move the menu hand toward the cursor, or some combination of both.
- **Example Scenes:**
 - [`HovercastDemo-QuickStart.unity`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity
/Assets/Hovercast/Demo/Scenes)
 - [`HovercastDemo-LeapVR.unity`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity
/Assets/Hovercast/Demo/Scenes)
 - [`HovercastDemo-LeapOnly-HeadMount.unity`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Demo/Scenes)
 - [`HovercastDemo-LeapOnly-TableMount.unity`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Demo/Scenes)

---
### LeapLook

[See the `LeapLook` module source code >](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Devices/LeapLook)

- **Menu:** controlled Leap Motion hand data (either the left or right hand).
- **Cursor:** controlled by the "look" orientation of any VR headset (using its `Transform` data).
- **Usage:**
 - The cursor appears near the center of your vision.
 - The cursor can optionally be pushed away from the menu hand (horizontally) to provide more room for the menu hand to move around without causing selections.
 - The menu appears when the menu hand has a "palm toward eyes" orientation.
 - You can look at the menu items to select them, or move the menu hand toward the cursor, or some combination of both.
- **Example Scenes:**
 - [`HovercastDemo-LeapLookVR.unity`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity
/Assets/Hovercast/Demo/Scenes)

---
### Test

[See the `Test` module source code >](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Devices/Test)

![Test Input animation](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-TestInput-865px.gif)

- **Menu:** controlled by the `Transform` data of a Unity object.
- **Cursor:** controlled by the `Transform` data of a Unity object.
- **Usage:**
 - Create a Unity object hierarchy as used in the example scene.
 - Change the "SideLeft/Menu" object's position and rotation to control the menu.
 - Change the "SideLeft/Menu" object's "Navigate Back Strength" to `1`, then `0`, to return to the active menu's parent level.
 - Change the "SideRight/Cursor" object's position to control the cursor.
- **Example Scenes:**
 - [`HovercastDemo-Test.unity`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity
/Assets/Hovercast/Demo/Scenes)