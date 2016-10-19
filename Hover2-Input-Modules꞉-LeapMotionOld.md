This module converts fingertips and palms into cursors. It references the "Pre-Orion" SDK, which is not compatible with later versions. The module's main component provides properties for using stabilized positions and for extending cursors beyond the ends of the fingers.

#### Cursors
[[Images/InputModule-LeapMotion-Cursor.gif|alt=LeapMotionOld Cursors]]
:camera: _Cursors attached to specific points on the LeapMotion hands_

This animation shows all the available cursors enabled simultaneously. A more common usage would be to enable only one or two cursors per hand.

#### SDK

This input module is compatible with the [Leap Motion (v2)](https://developer.leapmotion.com/v2) SDK.

#### Scene 

The input module scene is named **HoverInputModule-LeapMotionOld**, located in the `/Assets/Hover/InputModules/LeapMotionOld/Scenes` folder.

#### Installation

See the [Input Modules](Hover2 Input Modules) page for details about loading input module scenes and defining symbols. To install this input module via its pre-built scene:

1. Attach the `HoverSceneLoader` component to an object.
    1. For the "Scene Folder Path" and "Scene Name" properties, replace the "NAME" placeholder text with "LeapMotionOld".
    1. To load the scene before runtime, click the "Reload Scene" button.
1. Define the `HOVER_INPUT_LEAPMOTIONOLD` symbol.

To install this module manually:

1. Add the **LMHeadMountedRig** prefab to the scene.
1. Attach the [`HoverInputLeapMotionOld`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_input_modules_1_1_leap_motion_old_1_1_hover_input_leap_motion_old.html)
 component to the prefab's root object.
1. Define the `HOVER_INPUT_LEAPMOTIONOLD` symbol.

#### Component
[[Images/InputModule-LeapMotionOld-Component.png|alt=LeapMotionOld Component]]
:camera: _The `HoverInputLeapMotionOld` component_

- The "Cursor Data Provider" property will automatically attempt to find the `HoverCursorDataProvider` component (in the [HoverManagers prefab](Hover2 HoverManagers Prefab)).
- The "Leap Service Provider" and "Look Cursor Transform" properties will be set automatically.
- The "Use Stabilized Positions" property enables smoother cursor motion, but introduces lag.
- The "Extend Fingertip Distance" property pushes the cursors outward from the fingertips, in the forward-pointing direction of the finger.

#### Raycast Cursors
[[Images/InputModule-LeapMotion-Raycast.gif|alt=LeapMotionOld Raycasts]]
:camera: _All cursors set to "Is Raycast" mode_

This animation shows all the available cursors projecting raycast lines. Typically, a scene the requires raycast functionality would enable only one cursor per hand. Note that the "Palm" cursors use the hand's forward direction (which is perpendicular to the palm normal) as their raycast direction.