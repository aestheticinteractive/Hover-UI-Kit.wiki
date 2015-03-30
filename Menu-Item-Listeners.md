#### NOTE: This document is out-of-date as of March 30, 2015. While many of the general concepts remain correct, several of the script names and technical details have changed. Please see [issue #21](https://github.com/aestheticinteractive/Hovercast-VR-Menu/issues/21) for details and discussion. Updated documentation is coming soon.

---
When building the menu hierarchy in Unity, each menu item is created as an object with an attached [`HovercastNavItem`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/Navigation/HovercastNavItem.cs) script. To handle that menu item's events and actions, you'll also need to attach a custom "listener" script. Here's an example from the demo:

![Item with a custom HovercastNavItemListener](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-MenuData-Listener.png)

> _The "White" object contains a `HovercastNavItem` script and a custom [`DemoColorModeListener`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Demo/Navigation/DemoColorModeListener.cs) script._


---
#### Writing Custom Listeners

Each "listener" script that you create must inherit from the [`HovercastNavItemListener`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/Navigation/HovercastNavItemListener.cs) class. 

`HovercastNavItemListener` finds references to the associated `HovercastNavItem` and its core [`NavItem`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Core/Navigation/NavItem.cs). It also contains two `abstract` functions that subclasses must implement:

- `protected abstract void Setup();`: When this function is called, the reference to `NavItem` is available. You can attach your event listeners (with custom event handlers) to the `NavItem`.
- `protected abstract void BroadcastInitialValue();`: When this function is called, it is time to broadcast the menu item's initial value. This allows your application to initialize using the values set within the menu items.

---
#### In-Depth Example

The demo code provides [several examples](https://github.com/aestheticinteractive/Hovercast-VR-Menu/tree/master/Unity/Assets/Hovercast/Demo/Navigation) of custom listeners. The following discussion looks in-depth at the [`DemoColorModeListener`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Demo/Navigation/DemoColorModeListener.cs) script.

All of the demo's custom listeners inherit from a custom base class called [`DemoBaseListener`](https://github.com/aestheticinteractive/Hovercast-VR-Menu/blob/master/Unity/Assets/Hovercast/Demo/Navigation/DemoBaseListener.cs) (which, in turn, inherits from `HovercastNavItemListener`). `DemoBaseListener` finds references to the demo environment and menu settings, which are needed by several listeners.

The `DemoColorModeListener` script is used by three menu items within the "Color" section: "White", "Random", and "Custom". The code for this custom listener is short, but has several important details to consider:

- **`HueSlider` field:** This reference allows the "Custom" item to enable the "Hue" item, and the "White" and "Random" items to disable it. To set this reference in the Unity editor, you can drag the "Hue" object into the "Hue Slider" input box.

- **`Mode` field:** This selection allows the three "Color" radio options to share a custom listener. In Unity, each of these items has the applicable "Mode" selected. The event handler reacts differently for each different color mode.

- **`Setup()` function:** The code attaches an event handler to the `NavItem` reference (from the parent class). In this case, the `HandleValueChanged` handler will be called whenever the item's `OnValueChanged` event occurs.

- **`BroadcastInitialValue()` function:** The `HandleValueChanged` handler is called manually. This initializes the demo environment using the menu item's initial value.

- **`HandleValueChanged()` function:** This event handler function only completes when the item has been switched to the "on" state. It enables/disables the "Hue" slider (based on the selected "Mode") and also updates the demo environment's current color mode.




