The Hovercast interface provides an arc-shaped, hierarchical menu structure that attaches to a [cursor](Hover2-Cursors). By default, the interface follows the "Left Palm" cursor, and fades into view only when the cursor is facing the user's eyes.

The interface includes a button for opening and closing the menu, a button and gesture for navigating "back" in the menu hierarchy, and a non-interactive element for displaying the title of the active menu level. It displays one arc-shaped row of items at a time, and (upon item selections or other events) smoothly animates transitions between these rows.




## Overview

#### Location

The "Cast" input module is contained in the `/Assets/Hover/InterfaceModules/Cast` folder.

#### Installation

Use a "builder" component to generate this interface in your scene:

1. Create an empty GameObject named _Hovercast_.
1. Add the `HovercastBuilder` component to _Hovercast_.
    1. Modify the properties, if necessary.
    1. Click the "Build Interface" button.
1. Modify the properties, if necessary, within the newly-generated components.

#### Reference

See the [Hover.InputModules.Cast](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/namespace_hover_1_1_interface_modules_1_1_cast.html) namespace.




## Tutorials

#### Navigation

Hovercast is a hierarchical menu interface, where each level of the hierarchy is a row layout. Typically, an item selection is the trigger for a navigation action. When discussing navigation: a "back" action means moving toward the root row, and a "forward" action means moving deeper into the hierarchy.

The following steps describe how to connect an item's selection event to Hovercast's row-switching method, how to attach navigation information to the item, and how to adjust the item visually:

1. Select the item that will trigger the navigation.
1. Add the `HovercastRowSwitchingInfo` component to the item.
    1. Choose the target row (a `HoverLayoutArcRow` component) for the "Navigate To Row" property.
    1. Adjust the "Navigate Back" and "Row Entry Transition" properties, if desired.
1. Find the item's `HoverItemDataX` component, where `X` is the item type (for example, `HoverItemDataSelector`).
    1. Open the "Events" foldout section.
    1. Add an "On Selected Event" that points to `HovercastInterface.OnRowSwitched()`.
    1. Adjust the "Action" property to make the item's "arrow" icon appear. Recommended: use "Navigate In" for "forward" actions, and "Navigate Out" option for "back" actions.
1. Find the item renderer's `HoverCanvas` component (attached to the _Canvas_ object within the renderer).
    1. Adjust the "Alignment" property to set the position of the "arrow" icon. Recommended: use "Text Left And Icon Right" for "forward" actions, and "Left" for "back" actions.


## Components

TODO: Decide whether per-component info should really be here, or (more likely) placed only in the code reference. Better content here would probably be to highlight common settings/tasks for this interface, providing quick direction about how to achieve it, and where to find more info.

#### Builder

TODO

#### Interface

TODO

#### Open Transitioner

TODO

#### Row Transitioner

TODO

#### Highlight Preventer

TODO

#### Back Cursor Trigger

TODO

#### Active Direction

TODO

#### Mirror Switcher

TODO

#### Alpha Updater

TODO

#### Row Switching Info

TODO

#### Open Icons

TODO

#### Row Title

TODO