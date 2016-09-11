Cursors are points (in 3D space) that can interact with [items](Hover2-Items).



## Cursor Overview

#### Capabilities

A cursor uses a position and rotation in 3D space, and has a unique type (like "LeftIndex" or "RightThumb"). It also has a size and "trigger strength", which can be used for various purposes.

Each cursor can be set to one of two modes:

- Standard mode: The "input" point is the same as the "interactive" point.
- Raycast mode: The "input" point is the origin of a ray, which shoots in a direction based upon the point's rotation. The "interactive" point occurs where (and when) the ray hits an item.

Raycast mode offers some interesting options for interactions. When used with a cursor that is locked to the VR/AR headset, it enables items to be selected simply by looking at them. When used with a cursor attached to a fingertip, for example, it enables item to be selected with a "laser-pointer" type of interaction. In both scenarios, a Raycast cursor also provides a way to interact with distant items (without needing to move the cursor close them).

#### Input

The position and state of each cursor is typically controlled by a 3D input device (for example, a Leap Motion Controller, a Vive Controller, a VR/AR headset, etc.). The use of cursors makes it possible to implement **Hover UI Kit** support any 3D input device (via [input modules](TODO)) **TODO:link**.

#### Interaction

In **Hover UI Kit**, user interactions are greatly simplified by the use of single-point cursors. Regardless of the item type or input device, the user quickly learns that all items react (visually and functionally) to distance between the items and their cursors. There are no "hidden" gestures or poses to perform, no series of steps to guess or remember, and no requirements for traditional input devices (like a mouse or keyboard). Instead, a user needs only to bring a cursor near to an item, holding it there for a moment until the item selects. Visual indicators, on both the cursor and the item, teach and guide users the whole time.