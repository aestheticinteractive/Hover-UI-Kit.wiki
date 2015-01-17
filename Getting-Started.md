### General Setup

1. In Unity, find (or add) the Leap Motion `HandController` prefab in the scene. Henu will eventually provide support for more types of three-dimensional input, but currently only Leap Motion input is supported. 

1. In Unity, add a [`HenuSetup`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/Henu/Scripts/HenuSetup.cs) component to the same `GameObject` that has this `HandController` component. This ensures that the Henu graphics will be drawn in the same coordinate space as the Leap Motion hands.

### Navigation Data

1. Create [`NavItem`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/Henu/Scripts/Navigation/NavItem.cs) objects to represent the nested items and selections in your menu (example: [`DemoNavItems`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/HenuDemo/Scripts/DemoNavItems.cs)).

1. Create a class that implements [`INavDelegate`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/Henu/Scripts/Navigation/INavDelegate.cs) (example: [`DemoNavDelegate`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/HenuDemo/Scripts/DemoNavDelegate.cs)). This delegate is responsible for giving your `NavItem` list to Henu.

1. Create a subclass of [`HenuNavComponent`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/Henu/Scripts/HenuNavComponent.cs) (example: [`DemoNavComponent`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/HenuDemo/Scripts/DemoNavComponent.cs)). This component is responsible for giving your `INavDelegate` to Henu.

1. In Unity, find your [`HenuSetup`](https://github.com/aestheticinteractive/Henu/blob/master/Unity/Assets/Henu/Scripts/HenuSetup.cs) component. For the "Nav Delegate Provider" property, select the `GameObject` in your scene that contains your custom `HenuNavComponent`.
