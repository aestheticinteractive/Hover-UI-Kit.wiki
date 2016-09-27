An input module provides support for a particular input device, using device-specific data to control the [cursors](Hover2-Cursors) in a scene.




## Overview

#### Location

All input modules are contained within the `/Assets/Hover/InputModules/` folder.

#### Installation

There are three main steps for installing an input module in your project:

1. Install the device-related SDK(s).
1. Use "multi-scene editing" to load the input module's scene.
1. Set the input module's "Scripting Define Symbol".

#### Input Device SDKs

An input module **will not work** until you install the SDK(s) required for the input device.

Input modules typically depend on assets from a third-party SDK (for example, the "Leap Motion" input module uses a prefab, components, and the API from the Leap Motion SDK). These SDKs are not included within a **Hover UI Kit** release (or within its source repository).

#### Multiple Scenes

Each input module includes a scene that contains everything needed to use that particular input device. These scenes follow the naming convention "HoverInputModule-X", where "X" is the input module name.

To use an input module, drag the module's scene from the Unity "Project" window into the "Hierarchy" window ([learn about Multi-Scene Editing](https://docs.unity3d.com/Manual/MultiSceneEditing.html)). In many cases (especially for VR-related modules) the module's scene will contain cameras, so cameras in the main scene can be disabled.

Input module scenes can be loaded into your scene automatically. To enable this, attach the [`HoverSceneLoader`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_core_1_1_utils_1_1_hover_scene_loader.html) component to any object in your main scene. You'll need to replace the "NAME" placeholders in the string properties to match the input module name (like "LeapMotion" or "Vive"). When this script is present, the target input module scene is loaded whenever your open your main scene in the Unity editor, and whenever your scene starts executing (which is useful for creating app builds). You can also use the component's "Reload Scene" button to manually trigger the loading process.

_Note: an alternative approach would have been to create a single prefab for each input module. However, this would break any device-specific prefab references (for example, Leap Motion's "head-mounted rig" prefab). The scene-based approach maintains those prefab references, which should make it easier to upgrade to new device SDKs._

#### Define Symbols

An input module **will not work** until its "Scripting Define Symbol" has been defined. Each module scene includes a disabled GameObject (with a name starting with "NOTE:") that provides the symbol name. Symbol names follow the naming convention "HOVER_INPUT_X", where "X" is the input module name (all capital letters).

To set the symbol in Unity, go to Player settings > Other Settings > Scipting Define Symbols, add the symbol name, and hit `Enter` to confirm it ([learn more](https://docs.unity3d.com/Manual/PlatformDependentCompilation.html)).

All device-specific input module code is contained within `#if HOVER_INPUT_X` [preprocessor directives](https://msdn.microsoft.com/en-us/library/4y6tbswk.aspx). That code is _not_ included in compilation until the symbol is defined. This allows code from multiple input modules to be present even when your project does not include the relevant input device SDK.

#### Scene Copies

It is possible to copy the contents of an input module scene, then paste those contents into another scene. This avoids the use of Unity's multi-scene editing feature. This is not recommended, however. The contents of an input module scene may change over time, and referencing the scene itself (rather than copying its contents) will ensure the content stays up-to-date.




## Modules

#### None

It is possible to use **Hover UI Kit** without an input module. This is often useful for testing and debugging.

Without an input module installed, you are free to control the cursors manually. You can move each cursor via its transform, and adjust its behavior via component properties (in the Unity inspector). See the [Cursors](Hover2-Cursors) page to learn more.

#### LeapMotion

This module converts fingertips and palms into cursors. It references the "Orion" SDK, which is not compatible with previous versions. The module's main component provides properties for using stabilized positions and for extending cursors beyond the ends of the fingers.

- Scene: HoverInputModule-LeapMotion
- Symbol: `HOVER_INPUT_LEAPMOTION`
- SDK: [Leap Motion (Orion/v3+)](https://developer.leapmotion.com/get-started)
- Main Component: [`HoverInputLeapMotion`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_input_modules_1_1_leap_motion_1_1_hover_input_leap_motion.html)

#### LeapMotionOld

This module converts fingertips and palms into cursors. It references the "Pre-Orion" SDK, which is not compatible with later versions. The module's main component provides properties for using stabilized positions and for extending cursors beyond the ends of the fingers.

- Scene: HoverInputModule-LeapMotionOld
- Symbol: `HOVER_INPUT_LEAPMOTIONOLD`
- SDK: [Leap Motion (v2)](https://developer.leapmotion.com/v2)
- Main Component: [`HoverInputLeapMotionOld`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_input_modules_1_1_leap_motion_old_1_1_hover_input_leap_motion_old.html)

#### Vive

This module converts various positions on the Vive controllers into cursors. The module's main component provides properties to configure the local offsets (relative to the controller) that determine the cursor positions.

- Scene: HoverInputModule-Vive
- Symbol: `HOVER_INPUT_VIVE`
- SDK: [SteamVR](https://www.assetstore.unity3d.com/en/#!/content/32647)
- Main Component: [`HoverInputVive`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_input_modules_1_1_vive_1_1_hover_input_vive.html)