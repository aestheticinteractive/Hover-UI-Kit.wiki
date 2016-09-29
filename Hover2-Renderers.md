Renderers provide size, shape, and graphics for a target element (like an [item](Hover2-Items) or [cursor](Hover2-Cursors)). Each renderer creates a visual representation of their element, allows significant customization of its own behavior and appearance, and constantly updates (based on the element's interaction state) to display dynamic visual feedback for users.

A renderer is typically packaged as a Unity prefab, and applied to an element as a complete unit. Each renderer prefab contains a hierarchy of objects, which are primarily controlled by standardized components, and sometimes adjusted or extended using [renderer module](TODO) **TODO:link** components.

The renderer itself does not have a direct reference to its target element. Instead, the element is responsible for passing its data and state information into the renderer. The element does not need to know any details about the renderer; all element-specific renderers (like a cursor renderer) share a particular interface, allowing elements to swap between different renderer styles (regardless of appearance or internal structure).




## Overview

#### Updaters

Each renderer type (currently: item, cursor, and idle) has an "updater" component. This component is responsible for instantiating the renderer (via prefab) and continually passing information from the element into its renderer. The component attaches to the element itself (not the renderer).

For example, each item object uses the [`HoverRendererItemUpdater`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_core_1_1_renderers_1_1_items_1_1_hover_renderer_item_updater.html) component to pass item-related information into the renderer.

#### Renderer Programming Interface

Each renderer prefab has a [`HoverRenderer`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_core_1_1_renderers_1_1_hover_renderer.html)-based component (like [`HoverRendererButton`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_core_1_1_renderers_1_1_items_1_1_buttons_1_1_hover_renderer_button.html)) attached to its root object. This component is responsible for providing a consistent programming interface for querying and updating the renderer. There are currently four of these components: Button (for non-slider-type items), Slider, Cursor, and Idle.

#### Proximity

TODO (each renderer knows how to calculate the nearest point)

#### Indicators

TODO (passes highlight/selection progress through the renderer hierarchy)

#### Fills

TODO (controls visual layers, like background, highlight, selection, and edge)

#### Meshes

TODO (generates a mesh and continually updates it based on various factors)

#### Shapes

TODO (last because there are shape-specific components for fills, meshes, etc.)