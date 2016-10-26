The Hoverpanel interface provides an rectangular-shaped, hierarchical menu structure that can be placed anywhere in the virtual world. It displays one rectangular-shaped row of items at a time, and (upon item selections or other events) smoothly animates transitions between these rows.

[[Images/InterfaceModule-Hoverpanel-LeapMotion.gif|alt=Hoverpanel with Leap Motion]]
:camera: _Using the Hoverpanel interface with Leap Motion hands_



## Overview

#### Location

The "Panel" input module is contained in the `/Assets/Hover/InterfaceModules/Panel` folder.

#### Installation

Use a "builder" component to generate this interface in your scene:

1. Create an empty GameObject named _Hoverpanel_.
1. Add the `HoverpanelBuilder` component to _Hoverpanel_.
    1. Modify the properties, if necessary.
    1. Click the "Build Interface" button.
1. Modify the properties, if necessary, within the newly-generated components.

#### Reference

See the [Hover.InputModules.Panel namespace](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/namespace_hover_1_1_interface_modules_1_1_panel.html) for technical reference, and `/Assets/HoverExamples/Scenes/InterfaceModules-Panel.unity` for an example scene.




## Tutorials

#### Active Row

The Hoverpanel interface has one active row (of type `HoverLayoutRectRow`) at a time, and switches between rows automatically during navigation events. Before starting a scene, the active row determines which row will be visible when the scene starts. To change the active row:

1. Find the `HoverpanelInterface` component (attached to the main _Hoverpanel_ object).
    1. Set the "Active Row" property to the desired `HoverLayoutRectRow` component.
1. Disable the previously-active row's GameObject to hide it, so that it does not overlap the newly-active row. 

#### New Rows

The Hoverpanel interface is most useful when there are several rows of items, and the user can navigate between those rows. To add a new row:

1. Create an empty GameObject named _MyRow_, as a child of the _Hoverpanel/RowRoot_ object.
1. Add the `HoverLayoutRectRow` component to _MyRow_.
1. Create items as children of _MyRow_ (see [Getting Started](Hover2-Getting-Started) for instructions).
    1. Add the `HoverShapeRect` component to each item.

#### Navigation

Hoverpanel is a hierarchical menu interface, where each level of the hierarchy is a row layout. Typically, an item selection is the trigger for a navigation action. When discussing navigation: a "back" action means moving toward the root row, and a "forward" action means moving deeper into the hierarchy.

The following steps describe how to connect an item's selection event to Hoverpanel's row-switching method, attach navigation information to the item, and adjust the item visually:

1. Select the item that will trigger the navigation.
1. Add the `HoverpanelRowSwitchingInfo` component to the item.
    1. Choose the target row (a `HoverLayoutRectRow` component) for the "Navigate To Row" property.
    1. Adjust the "Navigate Back" and "Row Entry Transition" properties, if desired.
1. Find the item's `HoverItemDataX` component, where `X` is the item type (for example, `HoverItemDataSelector`).
    1. Open the "Events" foldout section.
    1. Add an "On Selected Event" that points to `HoverpanelInterface.OnRowSwitched()`.
    1. Adjust the "Action" property to make the item's "arrow" icon appear. Recommended: use "Navigate In" for "forward" actions, and "Navigate Out" option for "back" actions.
1. Find the item renderer's `HoverCanvas` component (attached to the _Canvas_ object within the renderer).
    1. Adjust the "Alignment" property to set the position of the "arrow" icon. Recommended: use "Text Left And Icon Right" for "forward" actions, and "Left" for "back" actions.

By default, the `HoverpanelBuilder` component will create example rows. These rows contain items that are configured for "back" and "forward" navigation.

#### Adjustments

The `HoverShapeRect` component (attached to the main _Hoverpanel_ object) has properties that control the interface's size.

The `HoverpanelRowTransitioner` component has properties that affect the interface's row-switching animations.