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

Use the steps for only one of the input modules below.