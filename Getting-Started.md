### General Setup

1. In Unity, find (or add) the Leap Motion `HandController` prefab in the scene. Henu will eventually provide support for more types of three-dimensional input, but currently only Leap Motion input is supported. 

1. In Unity, add a [`HenuSetup`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/Henu/Scripts/HenuSetup.cs) component to the same `GameObject` that has this `HandController` component. This ensures that the Henu graphics will be drawn in the same coordinate space as the Leap Motion hands.

### Navigation Data

1. Create [`NavItem`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/Henu/Scripts/Navigation/NavItem.cs) objects to represent the nested items and selections in your menu (example: [`DemoNavItems`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/HenuDemo/Scripts/DemoNavItems.cs)).

1. Create a class that implements [`INavDelegate`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/Henu/Scripts/Navigation/INavDelegate.cs) (example: [`DemoNavDelegate`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/HenuDemo/Scripts/DemoNavDelegate.cs)). This delegate is responsible for giving your `NavItem` list to Henu.

1. Create a subclass of [`HenuNavComponent`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/Henu/Scripts/HenuNavComponent.cs) (example: [`DemoNavComponent`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/HenuDemo/Scripts/DemoNavComponent.cs)). This component is responsible for giving your `INavDelegate` to Henu.

1. In Unity, select the desired `GameObject`, then add your custom `HenuNavComponent` as a component.

1. In Unity, find your [`HenuSetup`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/Henu/Scripts/HenuSetup.cs) component. To fill the "Nav Delegate Provider" property, select the `GameObject` in your scene that contains your custom `HenuNavComponent`.

### Customization

1. Optionally, create a subclass of [`HenuSettingsComponent`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/Henu/Scripts/HenuSettingsComponent.cs) (example: [`DemoSettingsComponent`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/HenuDemo/Scripts/DemoSettingsComponent.cs). You can use the provided [`HenuDefaultSettingsComponent`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/Henu/Scripts/Settings/HenuDefaultSettingsComponent.cs) to change the menu's overall colors, sizes, and fonts. A custom settings component is useful when you need specific menu items to have different settings or renderers.

1. Optionally, create custom renderers that implement [`IUiArcSegmentRenderer`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/Henu/Scripts/Display/IUiArcSegmentRenderer.cs), [`IUiPalmRenderer`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/Henu/Scripts/Display/IUiPalmRenderer.cs), or [`IUiCursorRenderer`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/Henu/Scripts/Display/IUiCursorRenderer.cs) (examples: the [default renderers](https://github.com/aestheticinteractive/Henu/tree/master/Unity/Assets/Henu/Scripts/Display/Default)). Custom renderers allow you to create entirely new graphics for menu items. Using `HenuSettingsComponent`, these renderers can be applied to all (or specific) menu items. 

1. In Unity, select the desired `GameObject`, then add `HenuDefaultSettingsComponent` (or your custom subclass) as a component.

1. In Unity, find your [`HenuSetup`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/Henu/Scripts/HenuSetup.cs) component. To fill the "Settings Provider" property, select the `GameObject` in your scene that contains your desired `HenuSettingsComponent`.
