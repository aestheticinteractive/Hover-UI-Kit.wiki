### [2016-12-19] The "Follow" input module will be included in the _next_ Hover UI Kit release. If you need it immediately, it is currently present in the `master` branch. See [issue #53](../issues/53) for the latest status.

---

This module converts Unity transforms to cursors. This is typically used to map the "Look" cursor (with "Is Raycast" enabled) to the position and orientation of a VR/AR headset. This enables "look at" (or "gaze") selections, which are especially useful for **mobile VR**, where a 3D input device may not be available.

### Cursors
[[Images/InputModule-Follow-Cursor.gif|alt=Follow Cursors]]
:camera: _A single cursor, with "Is Raycast" enabled, following a headset._

This animation shows only the "Look" cursor, however, the input module allows any cursor to be mapped to a transform.

### SDK

This input module is compatible with any VR/AR SDK that provides position and/or rotation information via Unity transforms. For example, many mobile VR setups (like **Gear VR** or **Google Cardboard VR**) control the Unity camera's rotation. Mapping the "Look" cursor to that camera transform provides immediate **Hover UI Kit** support for those devices, without needing a device-specific input module.

### Scene 

The input module scene is named **HoverInputModule-Follow**, located in the `/Assets/Hover/InputModules/Follow/Scenes` folder.

### Installation

See the [Input Modules](Input-Modules) page for details about loading input module scenes. To install this input module via its pre-built scene:

1. Attach the `HoverSceneLoader` component to an object.
    1. For the "Scene Folder Path" and "Scene Name" properties, replace the "NAME" placeholder text with "Follow".
    1. To load the scene before runtime, click the "Reload Scene" button.

To install this module manually:

1. Add a `Camera` to the scene.
1. Attach the [`HoverInputFollow`](http://aestheticinteractive.github.io/Hover-UI-Kit/html/class_hover_1_1_input_modules_1_1_follow_1_1_hover_input_follow.html)
 component to the camera object.
    1. Ensure that the "Look > Follow Transform" property is set to the camera's transform.

### Component
[[Images/InputModule-Follow-Component.png|alt=Follow Component]]
:camera: _The `HoverInputFollow` component_

- The "Cursor Data Provider" property will automatically attempt to find the `HoverCursorDataProvider` component (in the [HoverKit prefab](HoverKit-Prefab)).
- The "Look > Follow Transform" property will automatically be set to Unity's current `Camera.main.transform` value.

### Raycast Cursors

The "Look" cursor is almost always meant to be used with "Is Raycast" enabled. This allows interactions at a distance (a "laser-pointer" style of interaction) by projecting the cursor forward. This is particularly useful for VR/AR headsets which do not provide positional tracking or 3D input devices (like most mobile VR headsets), as it allows for interactions by simply looking at the desired item.