### Overview

Hovercast is an arc-shaped menu interface that follows the 3D position/rotation of a user's hand (or other input point). The interface provides virtual reality applications with support for complex controls and actions, all powered by simple, reliable movements and gestures.

A Hovercast menu supports many types of items, including selectors, checkboxes, radio sets, and sliders. These items can be organized into a hierarchy, allowing the user to navigate in/out of the nested menu levels.

Hovercast relies on the Hovercursor project to provide 3D cursor functionality. Using a cursor from Hovercursor, the user can make menu selections, set slider values, etc.

---
### Dependencies

Hovercast requires the following assemblies. Replace `[CAST_MODULE]` with the desired Hovercast input module (like `Leap`). Replace `[CURSOR_MODULE]` with the desired Hovercursor input module (like `Leap` or `Look`).

- `Hover.Common.dll`
- `Hover.Common.Input.[CAST_MODULE].dll` (if it exists)
- `Hover.Common.Input.[CURSOR_MODULE].dll` (if it exists)
- `Hover.Cursor.dll`
- `Hover.Cursor.Input.[CURSOR_MODULE].dll`
- `Hover.Cast.dll`
- `Hover.Cast.Input.[CAST_MODULE].dll`
- `Editor/Hover.Cast.Edit.dll` (must be placed in an `Editor` directory)

---
### Integration

Use the steps for only one of the input modules below. Note that Hovercast and Hovercursor can use different input modules.

**Cursor**

1. Add Hovercursor support using [these integration steps](Hovercursor#integration).

**"Leap" Input Module**

1. Add/configure the Leap Motion _HandController_ Prefab.
    1. Attach the `HovercastLeapInput` script to it.
        1. If head-mounted, set the "Active Palm Direction" property to [0, -1, 0].
        1. If table-mounted, set the "Active Palm Direction" property to [0, -0.5, -1].
1. Create an empty GameObject named _HovercastMenu_.
    1. Attach the `HovercastItemHierarchy` script to it.
1. Create empty GameObjects, each representing a menu item, as children of _HovercastMenu_ (or as children of other menu items).
    1. Attach the `HovercastItem` script to each.
        1. Enter a short string for the "Label" property.
        1. Select the desired option for the "Item Type" property.
        1. Adjust the other properties. Some properties are only available for specific item types.
1. Create an empty GameObject named _Hovercast_ as a child of _HandController_.
    1. Attach the `HovercastSetup` script to it.

**Optional Steps**

- Find _Hovercast_.
    - Attach the `HovercastItemVisualSettingsStandard` script to it.
        - Adjust the various properties.
    - Attach the `HovercastInteractionSettings` script to it.
        - Adjust the various properties.
- Find _Hovercast_'s `HovercastSetup` script.
    - Select a specific `HovercastItemHierarchy` instance for the "Item Hierarchy" property.
    - Select a specific `HovercursorSetup` instance for the "Hovercursor" property.
    - Select a specific `HovercastItemVisualSettings` instance for the "Default Item Visual Settings" property.
    - Select a specific `HovercastInteractionSettings` instance for the "Interaction Settings" property.
    - Select a specific `HovercastInput` instance for the "Input" property.
- Find any menu item GameObject (one with an attached `HovercastItem` script).
    - Attach the `HovercastItemVisualSettingsStandard` script to it.
        - Adjust the various properties.
    - Attach a custom-written, `HovercastItemVisualSettings`-based script to it (instead of the previous step).
        - Adjust any properties that it might have.
    - Attach a custom-written, `HovercastItemListener`-based script to it.
        - Adjust any properties that it might have.

**Technical Notes**

- `HovercastSetup` obtains its "Item Hierarchy" using the following priorities:
    1. Use the script specified in the "Item Hierarchy" property.
    1. Use the first `HovercastItemHierarchy`-based script found in the scene.
    1. Throw an exception.
- `HovercastSetup` obtains its "Hovercursor" using the following priorities:
    1. Use the script specified in the "Hovercursor" property.
    1. Use the first `HovercursorSetup`-based script found in the scene.
    1. Throw an exception.
- `HovercastSetup` obtains its "Default Item Visual Settings" using the following priorities:
    1. Use the script specified in the "Default Item Visual Settings" property.
    1. Create, attach, and use the default `HovercastItemVisualSettingsStandard` script.
- `HovercastSetup` obtains its "Interaction Settings" using the following priorities:
    1. Use the script specified in the "Interaction Settings" property.
    1. Use the first `HovercastInteractionSettings`-based script found in the scene.
    1. Create, attach, and use the default `HovercastInteractionSettings` script.
- `HovercastSetup` obtains its "Input" using the following priorities:
    1. Use the script specified in the "Input" property.
    1. Use the first `HovercastInput`-based script found in the scene.
    1. Throw an exception.
- A GameObject that representings a menu item (which has an `HovercastItem` script attached) can also have:
    - One `HovercastItemVisualSettings`-based script attached, which changes only that item's visual settings.
    - One or more `HovercastItemListener`-based scripts attached, which allow for custom handling of that item's events.