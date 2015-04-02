### Assemblies

Hovercursor requires the following assemblies. Replace `[MODULE]` with the desired input module (like `Leap` or `Look`).

- `Hover.Common.dll`
- `Hover.Common.Input.[MODULE].dll` (if it exists)
- `Hover.Cursor.dll`
- `Hover.Cursor.Input.[MODULE].dll`

---
### Prerequisites

1. Download [the latest **Hover VR** release](https://github.com/aestheticinteractive/Hover-VR-Interface-Kit/releases), then import it into your Unity project.

---
### Input Modules

Use the steps for only one of the input modules below.

##### `Leap`

1. Add/configure the Leap Motion _HandController_ Prefab.
    1. Attach the `HovercursorLeapInput` script to it.
1. Create an empty GameObject named _Hovercursor_ as a child of _HandController_.
    1. Attach the `HovercursorSetup` script to it.

##### `Look`

1. Create an empty GameObject named _Hovercursor_.
    1. Attach the `HovercursorSetup` script to it.
    1. Attach the `HovercursorLookInput` script to it.
        1. Select a GameObject for the "Headset Camera Transform" property.

---
### Optional Steps

- Find _Hovercursor_.
    - Attach the `HovercursorVisualSettingsStandard` script to it.
        - Adjust the various properties.
- Find _Hovercursor_'s `HovercursorSetup` script.
    - Select a `Transform` for the "Camera Transform" property.
    - Select a specific `HovercursorVisualSettings` instance for the "Default Visual Settings" property.
    - Select a specific `HovercursorInput` instance for the "Input" property.

---
### Technical Notes

- `HovercursorSetup` obtains its "Default Visual Settings" using the following priorities:
    1. Use the script specified in the "Default Visual Settings" property.
    1. Use the first `HovercursorVisualSettings`-based script found in the scene.
    1. Create, attach, and use the default `HovercursorVisualSettingsStandard` script.
- `HovercursorSetup` obtains its "Input" using the following priorities:
    1. Use the script specified in the "Input" property.
    1. Use the first `HovercursorInput`-based script found in the scene.
    1. Throw an exception.
- `HovercursorSetup` uses the "Camera Transform" property to ensure that the cursor elements always face toward the desired object. This object should either represent the camera itself, or the center of two VR cameras.
- `HovercursorLookInput` uses the "Headset Camera Transform" property to fire a ray (relative to this transform) the `Vector3.forward` direction. The "Look" cursor appears at the intersection of this ray and the nearest interaction plane.