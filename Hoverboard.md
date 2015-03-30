### Overview

Hoverboard is a user interface that places buttons onto three-dimensional planes. The interface provides virtual reality applications with support for complex controls and actions, all powered by simple, reliable movements and gestures.

The Hoverboard interface planes can be fixed in position relative to a camera (like a HUD), relative to an object (like a panel on the user's arm), or relative to the world (like buttons on a desk).

Hoverboard relies on the Hovercursor project to provide 3D cursor functionality. Using a cursor from Hovercursor, the user can select buttons and interact with the interface.

---
### Dependencies

Hoverboard requires the following assemblies. Replace `[CURSOR_MODULE]` with the desired Hovercursor input module (like `Leap` or `Look`).

- `Hover.Common.dll`
- `Hover.Common.Input.[CURSOR_MODULE].dll` (if it exists)
- `Hover.Cursor.dll`
- `Hover.Cursor.Input.[CURSOR_MODULE].dll`
- `Hover.Board.dll`
- `Editor/Hover.Board.Edit.dll` (must be placed in an `Editor` directory)

---
### Integration

Note that Hoverboard is still very new. This setup process (notably, creation of the panel/grid layouts) may change dramatically.

**Cursor**

1. Add Hovercursor support using [these integration steps](Hovercursor#integration).

**Board**

1. Create empty GameObjects, each representing a panel (3D plane). These can be children of any GameObject.
    1. Set the position, rotation, and scale for each.
    1. Attach the `HoverboardPanel` script to each.
1. Create empty GameObjects, each representing an item grid, as children of the desired panel GameObject.
    1. Attach the `HoverboardGrid` script to each.
        1. Adjust the various properties to determine the grid's position and arrangement on the panel.
1. Create empty GameObjects, each representing a selectable item, as children of the desired grid GameObject.
    1. Attach the `HoverboardItem` script to each.
        1. Enter a short string for the "Label" property.
        1. Enter the item's width (relative to its fixed height) for the "Width" property.
1. Create an empty GameObject named _Hoverboard_ as a child/sibling of _Hovercursor_.
    1. Attach the `HoverboardSetup` script to it.

**Optional Steps**

- Find _Hoverboard_.
    - Attach the `HoverboardItemVisualSettingsStandard` script to it.
        - Adjust the various properties.
    - Attach the `HoverboardProjectionVisualSettingsStandard` script to it.
        - Adjust the various properties.
    - Attach the `HoverboardInteractionSettings` script to it.
        - Adjust the various properties.
- Find _Hoverboard_'s `HoverboardSetup` script.
    - Select one or more specific `HoverboardPanel` instances for the "Panels" property array.
    - Select a specific `HovercursorSetup` instance for the "Hovercursor" property.
    - Select a specific `HoverboardItemVisualSettings` instance for the "Default Item Visual Settings" property.
    - Select a specific `HoverboardProjectionVisualSettings` instance for the "Projection Visual Settings" property.
    - Select a specific `HoverboardInteractionSettings` instance for the "Interaction Settings" property.
- Find any item GameObject (one with an attached `HoverboardItem` script).
    - Attach the `HoverboardItemVisualSettingsStandard` script to it.
        - Adjust the various properties.
    - Attach a custom-written, `HoverboardItemVisualSettings`-based script to it (instead of the previous step).
        - Adjust any properties that it might have.
    - Attach a custom-written, `HoverboardItemListener`-based script to it.
        - Adjust any properties that it might have.

**Technical Notes**

- `HoverboardSetup` obtains its "Panels" using the following priorities:
    1. Use the scripts specified in the "Panels" property array.
    1. Use every `HoverboardPanel`-based script found in the scene.
    1. Throw an exception.
- `HoverboardSetup` obtains its "Hovercursor" using the following priorities:
    1. Use the script specified in the "Hovercursor" property.
    1. Use the first `HovercursorSetup`-based script found in the scene.
    1. Throw an exception.
- `HoverboardSetup` obtains its "Default Item Visual Settings" using the following priorities:
    1. Use the script specified in the "Default Item Visual Settings" property.
    1. Create, attach, and use the default `HoverboardItemVisualSettingsStandard` script.
- `HoverboardSetup` obtains its "Projection Visual Settings" using the following priorities:
    1. Use the script specified in the "Projection Visual Settings" property.
    1. Use the first `HoverboardProjectionVisualSettings`-based script found in the scene.
    1. Create, attach, and use the default `HoverboardProjectionVisualSettingsStandard` script.
- `HoverboardSetup` obtains its "Interaction Settings" using the following priorities:
    1. Use the script specified in the "Interaction Settings" property.
    1. Use the first `HoverboardInteractionSettings`-based script found in the scene.
    1. Create, attach, and use the default `HoverboardInteractionSettings` script.
- A GameObject that represents an item (which has an `HoverboardItem` script attached) can also have:
    - One `HoverboardItemVisualSettings`-based script attached, which changes only that item's visual settings.
    - One or more `HoverboardtItemListener`-based scripts attached, which allow for custom handling of that item's events.