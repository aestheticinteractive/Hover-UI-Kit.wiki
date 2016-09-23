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

#### Navigation

TODO (how to setup navigation via item events)

#### Reference

[TODO](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/namespace_hover_1_1_interface_modules_1_1_cast.html)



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