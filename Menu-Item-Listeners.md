When building the menu hierarchy in Unity, each menu item is created as an object with an attached [`HovercastNavItem`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/Navigation/HovercastNavItem.cs) script. To handle that menu item's events and actions, you'll also need to attach a custom "listener" script. Here's an example from the demo:

![Item with a custom HovercastNavItemListener](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-MenuData-Listener.png)

> _The "White" object contains a `HovercastNavItem` script and a custom [`DemoColorModeListener`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Demo/Navigation/DemoColorModeListener.cs) script._


---
Each "listener" script that you create must inherit from the [`HovercastNavItemListener`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/Navigation/HovercastNavItemListener.cs) class. 

`HovercastNavItemListener` finds references to the associated `HovercastNavItem` and its core [`NavItem`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/Navigation/NavItem.cs). It also contains two `abstract` functions that subclasses must implement:

- `protected abstract void Setup();`: When this function is called, the reference to `NavItem` is available. You can attach your event listeners (with custom event handlers) to the `NavItem`.
- `protected abstract void BroadcastInitialValue();`: When this function is called, it is time to broadcast the menu item's initial value. This allows your application to initialize using the values set within the menu items.



