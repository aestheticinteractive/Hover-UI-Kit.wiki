Items are a core part of **Hover UI Kit**, and are built to be extremely flexible. You can:

- Configure them for a variety of behaviors (like a checkbox or slider).
- Listen for their events to trigger changes in a scene.
- Render them with any shape, size, or visual appearance.
- Position, rotate, arrange, and animate them within any layout.
- Modify functionality or appearance in the Unity editor and at runtime.



## Item Overview

#### Structure

Each item has one main GameObject with several item-specific components attached to it. These components handle the item's functionality -- data, states, events, etc. This functional portion is typically referred to simply as the **item**.

The item's main GameObject has a child GameObject (often a prefab reference), with its own hierarchy of objects and components. These components handle the item's visual appearance -- shape, size, colors, textures, fonts, indicator styles, animations, etc. This visual portion is typically referred to as the **renderer**.

Each item needs a compatible renderer (for example, the renderer provides a "hit area" for item selections). However, the item is not dependent upon any particular structure or graphics within the renderer. Instead, the renderer is responsible for updating itself using the latest information from the item.

#### Types

Each item type provides a different behavior. The item type is also reflected in the visual display provided by a renderer. The following list describes the available item types:

|Type|Description|Default Renderer|
|:---|:---|:---|
|Selector|A "trigger" style button with no on/off state.|Button. Shows no icon.|
|Sticky|A "press-and-hold" style button that stays selected until the cursor moves far enough away from it.|Button. Shows a sticky icon.|
|Checkbox|A button that toggles an on/off state upon selection.|Button. Shows a filled/unfilled checkbox icon.|
|Radio|A button that toggles on when selected directly, but toggles off when another item within its "radio group" is selected.|Button. Shows a filled/unfilled radio icon.|
|Slider|A "track" that represents a range of values, with a "handle" (a sub-item "Sticky" button) that moves along the track to select a value within the range.|Slider. Contains a track with segments and tick marks, and a handle that shows a slider icon.|
|Text|A non-selectable item.|Button. Shows no icon.|

#### Transform

Use the item's transform (not the renderer's transform) to move and rotate the item. 

Note: when items are grouped within a [layout](TODO) **TODO:link**, the layout will control some aspects of the item's position and rotation.