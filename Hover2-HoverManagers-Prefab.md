The **HoverManagers** prefab contains components that provide manager, settings, and cursor components that are used to power **Hover UI Kit** within a Unity scene. Placing this prefab into your scene is the first step toward using **Hover UI Kit** in your app or project. 

The following sections describe the purpose and configurable properties of each component.




## Root Level

#### Items Manager

The [`HoverItemsManager`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_core_1_1_items_1_1_managers_1_1_hover_items_manager.html) component is responsible for maintaining a list of all the [items](TODO) **TODO:link** in your scene. It finds an initial list of items at startup, and also tracks items as they are added or removed during runtime. It provides `public` methods for querying the item lists.

This component triggers events when the item list is first initialized, when an item is added at runtime, and when an item is removed at runtime.

#### Raycast Manager

The [`HoverItemsRaycastManager`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_core_1_1_items_1_1_managers_1_1_hover_items_raycast_manager.html) component is responsible for calculating the best/nearest results for each raycast-enabled cursor. Unlike standard cursors, raycast-enabled cursors can have both "origin" and "hit" positions, where the "hit" position is the best/nearest intersection between the ray and a particular item.

This component has a "Cursor Data Provider" property, which is pre-set to the provider within the prefab.

#### Highlight Manager

The [`HoverItemsHighlightManager`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_core_1_1_items_1_1_managers_1_1_hover_items_highlight_manager.html) component is responsible for comparing the highlight states of all items in the scene. It updates the state of items and cursors using this scene-wide information (for example: telling an item that it is the closest to a cursor, compared to all other items).

This component has a "Cursor Data Provider" property, which is pre-set to the provider within the prefab.

#### Sticky Manager

The [`HoverItemsStickyManager`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_core_1_1_items_1_1_managers_1_1_hover_items_sticky_manager.html) component is responsible for watching the "sticky-selection" states of all items in the scene. It updates the state of cursors using this scene-wide information (for example: telling a cursor which "sticky-selection(s)" it is currently controlling).

This component has a "Cursor Data Provider" property, which is pre-set to the provider within the prefab.

#### Radio Manager

The [`HoverItemsRadioManager`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_core_1_1_items_1_1_managers_1_1_hover_items_radio_manager.html) component ensures that no more than one radio item is selected within each radio group.
