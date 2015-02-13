![Quick Start animation](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-QuickStart-865px.gif)

[View the full-sized animation >](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-QuickStart.gif)

---
This "Quick Start" guide shows you how to attach a simple Hovercast menu to **Leap Motion**'s hand input. The following steps match up with the animation above. You can also load the ["Quick Start" Unity scene](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Demo/Scenes).

---
#### Step-By-Step

1. Create a new scene with a camera at the origin.
1. Add a Leap Motion "HandController" prefab to the scene.
1. Move and reorient "HandController" for head-mounted usage.
1. Attach `HovercastLeapInputProvider` to "HandController".
1. Create a child of "HandController", named "Hovercast".
1. Attach `HovercastSetup` to "Hovercast".
1. Drag "HandController" to `HovercastSetup`'s "Input Provider" field.