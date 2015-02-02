### General Setup

1. In Unity, find (or add) the Leap Motion `HandController` prefab in the scene. Hovercast will eventually provide support for more types of three-dimensional input, but currently only Leap Motion input is supported. 

1. In Unity, add a [`HovercastSetup`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/HovercastSetup.cs) component to the same `GameObject` that has this `HandController` component. This ensures that the Hovercast graphics will be drawn in the same coordinate space as the Leap Motion hands.

### Navigation Data

1. Create [`NavItem`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Core/Navigation/NavItem.cs) objects to represent the nested items and selections in your menu (example: [`DemoNavItems`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Demo/DemoNavItems.cs)).

1. Create a class that implements [`INavDelegate`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Core/Navigation/INavDelegate.cs) (example: [`DemoNavDelegate`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Demo/DemoNavDelegate.cs)). This delegate is responsible for giving your `NavItem` list to Hovercast.

1. Create a subclass of [`HovercastNavComponent`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Core/HovercastNavComponent.cs) (example: [`DemoNavComponent`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Demo/DemoNavComponent.cs)). This component is responsible for giving your `INavDelegate` to Hovercast.

1. In Unity, select the desired `GameObject`, then add your custom `HovercastNavComponent` as a component.

1. In Unity, find your [`HovercastSetup`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/HovercastSetup.cs) component. To fill the "Nav Delegate Provider" property, select the `GameObject` in your scene that contains your custom `HovercastNavComponent`.

### Customization

1. Optionally, create a subclass of [`HovercastSettingsComponent`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Core/HovercastSettingsComponent.cs) (example: [`DemoSettingsComponent`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Demo/DemoSettingsComponent.cs). You can use the provided [`HovercastDefaultSettingsComponent`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Core/Settings/HovercastDefaultSettingsComponent.cs) to change the menu's overall colors, sizes, and fonts. A custom settings component is useful when you need specific menu items to have different settings or renderers.

1. Optionally, create custom renderers that implement [`IUiArcSegmentRenderer`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Core/Display/IUiArcSegmentRenderer.cs), [`IUiPalmRenderer`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Core/Display/IUiPalmRenderer.cs), or [`IUiCursorRenderer`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Core/Display/IUiCursorRenderer.cs) (examples: the [default renderers](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Core/Display/Default)). Custom renderers allow you to create entirely new graphics for menu items. Using `HovercastSettingsComponent`, these renderers can be applied to all (or specific) menu items. 

1. In Unity, select the desired `GameObject`, then add `HovercastDefaultSettingsComponent` (or your custom subclass) as a component.

1. In Unity, find your [`HovercastSetup`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/HovercastSetup.cs) component. To fill the "Settings Provider" property, select the `GameObject` in your scene that contains your desired `HovercastSettingsComponent`.
