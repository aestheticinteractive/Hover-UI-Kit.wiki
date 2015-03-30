### Overview

Hovercursor provides cursor functionality for all other Hover VR interfaces. 

Each interface (like Hovercast and Hoverboard) registers its own [`IHovercursorDelegate`](../../blob/master/Core/Solution/Hover.Cursor/State/IHovercursorDelegate.cs) via the [`HovercursorState.AddDelegate()`](../../blob/master/Core/Solution/Hover.Cursor/State/HovercursorState.cs#L109) method. This delegate tells Hovercursor about the interface's cursor type requirements, current state, active items, and active interaction planes.

---
### Dependencies

Hovercursor requires the following assemblies. Replace `[MODULE]` with the desired input module (like `Leap` or `Look`).

- `Hover.Common`
- `Hover.Common.Input.[MODULE]` (if it exists)
- `Hover.Cursor`
- `Hover.Cursor.Input.[MODULE]`


---
### Integration

**"Leap" Input Module**

1. Place the Leap Motion _HandController_ Prefab into the scene.
    1. Attach the `HovercursorLeapInput` script to it.
1. Create an empty GameObject named _Hovercursor_ as a child of _HandController_.
    1. Attach the `HovercursorSetup` script to it.
        1. Select a GameObject for the "Camera Transform" property. The cursor elements will always face toward this object.
        1. Optional: Select a specific `HovercursorVisualSettings` for the "Default Visual Settings" property.
        1. Optional: Select a specific `HovercursorInput` for the "Input" property.

**Optional Steps**

- Find _Hovercursor_.
    - Attach the `HovercursorVisualSettings` script to it.
        - Configure the settings as desired.

**Notes**

- `HovercursorSetup` handles "Default Visual Settings" using the following priorities:
    1. Use the script specified in the "Default Visual Settings" property.
    1. Use the first `HovercursorVisualSettings` script found in the scene.
    1. Create, attach, and use the default `HovercursorVisualSettingsStandard` script.