The **HoverManagers** prefab contains components that provide manager, settings, and cursor components that are used to power **Hover UI Kit** within a Unity scene. Placing this prefab into your scene is the first step toward using **Hover UI Kit** in your app or project. 

The following sections describe the purpose and configurable properties of each component.




## Root Level

This section describes components that are attached at the root level of the prefab (the _HoverManagers_ object).

#### Items Manager

The [`HoverItemsManager`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_core_1_1_items_1_1_managers_1_1_hover_items_manager.html) component is responsible for maintaining a list of all the [items](TODO) **TODO:link** in your scene. It finds an initial list of items at startup, and then tracks items as they are added or removed during runtime. It provides methods for querying the item list in various ways.

This component triggers events when the item list is first initialized, when an item is added at runtime, and when an item is removed at runtime.

#### Raycast Manager

The [`HoverItemsRaycastManager`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_core_1_1_items_1_1_managers_1_1_hover_items_raycast_manager.html) component is responsible for calculating the best/nearest results for each raycast-enabled cursor. Unlike standard cursors, raycast-enabled cursors can have both "origin" and "hit" positions, where the "hit" position is the best/nearest intersection between the ray and a particular item.

#### Highlight Manager

The [`HoverItemsHighlightManager`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_core_1_1_items_1_1_managers_1_1_hover_items_highlight_manager.html) component is responsible for comparing the highlight states of all items in the scene. It updates items and cursors using this scene-wide information (for example: telling an item that it is the closest to a cursor, compared to all other items).

#### Sticky Manager

The [`HoverItemsStickyManager`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_core_1_1_items_1_1_managers_1_1_hover_items_sticky_manager.html) component is responsible for watching the "sticky-selection" states of all items in the scene. It updates cursors using this scene-wide information (for example: telling a cursor which "sticky-selection(s)" it is currently controlling).

#### Radio Manager

The [`HoverItemsRadioManager`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_core_1_1_items_1_1_managers_1_1_hover_items_radio_manager.html) component ensures that no more than one radio item is selected within each radio group.




## Cursor Level

This section describes cursor-related components that are attached below the root level of the prefab (the _HoverManagers/Cursors_ object and its children).

#### Cursor Data Provider

The [`HoverCursorDataProvider`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_core_1_1_cursors_1_1_hover_cursor_data_provider.html) component is responsible for maintaining a list of all the cursors. It serves as a shared interface for all other components to obtain cursors (and their data).

This component provides methods for obtaining cursors by cursor type. It also provides methods, which are typically used by [input modules](TODO) **TODO:link**, to report whether each particular cursor is available.

#### Cursor Objects

Individual cursors are child objects of the _HoverManagers/Cursors_ object, such as:

- _HoverManagers/Cursors/LeftHand/LeftIndex_
- _HoverManagers/Cursors/RightHand/RightThumb_
- _HoverManagers/Cursors/Look_

For more detailed discussion, please see the [cursor](TODO) **TODO:link** documentation.

Note that each cursor object contains a sphere mesh, which can be made visible by enabling the cursor's `MeshRenderer` component. This can be helpful for debugging. It also allows you to select a cursor object by clicking its sphere in the Unity "scene" view (rather than selecting it via the Unity inspector).