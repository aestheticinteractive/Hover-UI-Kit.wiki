### [2016-12-16] New per-cursor settings in the "Vive" input module will be included in the _next_ Hover UI Kit release. If you need these immediately, they are currently present in the `master` branch. 

---

This module converts various positions on the Vive controllers into cursors. The module's main component provides properties to configure the local offsets (relative to the controller) that determine the cursor positions.

### Cursors
[[Images/InputModule-Vive-Cursor.gif|alt=Vive Cursors]]
:camera: _Default cursor positions for the Vive controllers_

This animation shows all the available cursors enabled simultaneously. A more common usage would be to enable only one or two cursors per controller. The "Pinky" cursors, which are placed on the "inside edge" of both controllers, are pre-configured for use with the [Hovercast](Interface-Modules꞉-Cast) interface.

### SDK

This input module is compatible with the [SteamVR](https://www.assetstore.unity3d.com/en/#!/content/32647) SDK.

### Scene 

The input module scene is named **HoverInputModule-Vive**, located in the `/Assets/Hover/InputModules/Vive/Scenes` folder.

### Installation

See the [Input Modules](Input-Modules) page for details about loading input module scenes and defining symbols. To install this input module via its pre-built scene:

1. Attach the `HoverSceneLoader` component to an object.
    1. For the "Scene Folder Path" and "Scene Name" properties, replace the "NAME" placeholder text with "Vive".
    1. To load the scene before runtime, click the "Reload Scene" button.
1. Define the `HOVER_INPUT_VIVE` symbol.

To install this module manually:

1. Add the **[CameraRig]** prefab to the scene.
1. Attach the [`HoverInputVive`](http://aestheticinteractive.github.io/Hover-UI-Kit/html/class_hover_1_1_input_modules_1_1_vive_1_1_hover_input_vive.html)
 component to the prefab's root object.
1. Define the `HOVER_INPUT_VIVE` symbol.

### Input Component
[[Images/InputModule-Vive-Component.png|alt=Vive Component]]
:camera: _The `HoverInputVive` component, with per-cursor properties_

- The "Cursor Data Provider" property will automatically attempt to find the `HoverCursorDataProvider` component (in the [HoverKit prefab](HoverKit-Prefab)).
- The "Steam Controllers" and "Look Cursor Transform" properties will be set automatically.
- The per-cursor properties (like "Left Palm" and "Right Index") are pre-configured with default values.

The following properties can be set independently for each cursor:

|Property|Description|
|:---|:---|
|*Local Position/Rotation*|Applied to the cursor as local offsets from the controller center.|
|*Trigger Strength Input*|The axis/button that controls the cursor's "Trigger Strength".|
|*Cursor Size Input*|The axis/button that controls the cursor's "Size".|
|*Min/Max Size*|The cursor's size boundaries. By default, the cursor is sized via the midpoint between these two values.|

The two "Input" properties allow the following selections:

|Option|Description|
|:---|:---|
|*None*|Ignores input, defaults to 0% (trigger strength) or 50% (cursor size). |
|*Trigger*|Uses the trigger's linear value.|
|*Touchpad Y*|Uses the touchpad's linear value from down to up.|
|*Touchpad Up*|Uses the touchpad's linear value from center to up.|
|*Touchpad Down*|Uses the touchpad's linear value from center to down.|
|*Touchpad X*|Uses the touchpad's linear value from left to right.|
|*Touchpad Left*|Uses the touchpad's linear value from center to left.|
|*Touchpad Right*|Uses the touchpad's linear value from center to right.|
|*Touchpad Touch*|Uses the touchpad "touch" state's boolean value.|
|*Touchpad Press*|Uses the touchpad "press" state's boolean value.|
|*Grip Press*|Uses the grip (on the controller sides) button's boolean value.|
|*Menu Press*|Uses the menu (above the touchpad) button's boolean value.|

### Raycast Cursors
[[Images/InputModule-Vive-Raycast.gif|alt=Vive Raycasts]]
:camera: _All cursors set to "Is Raycast" mode_

This animation shows all the available cursors projecting raycast lines. Typically, a scene the requires raycast functionality would enable only one cursor per controller.