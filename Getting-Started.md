### Overview

This document will walk through the process of adding Hovercast to your project. The integration process is summarized by the following steps:

1. Attach Hovercast to the scene.
1. Create the menu hierarchy, items, and actions.
1. Add optional customizations for the entire menu and individual items.
1. Link your navigation, customization, and input providers to Hovercast.

---
_These instructions and examples are based on the ["LeapVR" demo scene](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Demo/Scenes). This particular scene (in **Unity 3D**) uses **Oculus Rift** cameras and **Leap Motion** input. See the other demo scenes for variations._

---
### 1. Attach Hovercast

Hovercast's main script is called [`HovercastSetup`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/HovercastSetup.cs). This script is responsible for generating and updating the menu. The first step is to attach it to the scene correctly.

When using **Leap Motion** input, `HovercastSetup` must be attached as a child of Leap Motion's "HandController" object. In general, `HovercastSetup` needs to be in the same coordinate system as the 3D input. This keeps Hovercast anchored in the correct position and orientation, allowing the menu's graphics to stay aligned with the 3D input.
 
![HovercastSetup is a child of HandController](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-Setup-HandController.png)

_The "Hovercast" object is a child of "HandController", and contains a `HovercastSetup` script._

---
### 2. Create Menu Items

...
![Hierarchy](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-MenuData-Hierarchy.png)

### 3. Add Customizations

...

### 4. Link Providers

...