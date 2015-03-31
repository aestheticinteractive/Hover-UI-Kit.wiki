When building the item hierarchy in Unity, each item is created as an GameObject with an attached [`HovercastItem`](../blob/master/Core/Solution/Hover.Cast/Items/HovercastItem.cs) script. To handle that item's events and actions, you'll also need to attach a custom "listener" script. Here's an example from the demo:

![Item with a custom HovercastNavItemListener](http://www.aestheticinteractive.com/clients/hovercast/docs/Hovercast-MenuData-Listener.png)

> _The "White" object contains a `HovercastItem` script and a custom [`DemoColorModeListener`](../blob/master/Unity/Assets/Hover/Demo/CastCubes/Items/DemoColorModeListener.cs) script._


---
#### Writing Custom Listeners

Each "listener" script that you create must inherit from the [`HovercastItemListener`](../blob/master/Core/Solution/Hover.Cast/Items/HovercastItemListener.cs) class. 

`HovercastItemListener` finds references to the associated `HovercastItem` and its core [`IBaseItem`](../blob/master/Core/Solution/Hover.Common/Items/IBaseItem.cs). It also contains two `abstract` methods that subclasses must implement:

- `protected abstract void Setup()`: When this method is called, the reference to `IBaseItem` is available. You can attach your event listeners (with custom event handlers) to the `IBaseItem`.
- `protected abstract void BroadcastInitialValue()`: When this method is called, it is time to broadcast the menu item's initial value. This allows your application to initialize using the values set within the menu items.

---
#### In-Depth Example

The demo code provides [several examples](../tree/master/Unity/Assets/Hover/Demo/CastCubes/Items) of custom listeners. The following discussion looks in-depth at the [`DemoColorModeListener`](../blob/master/Unity/Assets/Hover/Demo/CastCubes/Items/DemoColorModeListener.cs) script.

All of the demo's custom listeners inherit from a custom base class called [`DemoBaseListener`](../blob/master/Unity/Assets/Hover/Demo/CastCubes/Items/DemoBaseListener.cs) (which, in turn, inherits from `HovercastItemListener`). `DemoBaseListener` finds references to the demo environment and menu settings, which are needed by several listeners.

The `DemoColorModeListener` script is used by three menu items within the "Color" section: "White", "Random", and "Custom". The code for this custom listener is short, but has several important details to consider:

- **`HueSlider` field:** This reference allows the "Custom" item to enable the "Hue" item, and the "White" and "Random" items to disable it. To set this reference in the Unity editor, you can drag the "Hue" object into the "Hue Slider" input box.

- **`Mode` field:** This selection allows the three "Color" radio options to share a custom listener. In Unity, each of these items has the applicable "Mode" selected. The event handler reacts differently for each different color mode.

- **`Setup()` method:** The code attaches an event handler to the `NavItem` reference (from the parent class). In this case, the `HandleValueChanged` handler will be called whenever the item's `OnValueChanged` event occurs.

- **`BroadcastInitialValue()` method:** The `HandleValueChanged` handler is called manually. This initializes the demo environment using the menu item's initial value.

- **`HandleValueChanged()` method:** This event handler method only completes when the item has been switched to the "on" state. It enables/disables the "Hue" slider (based on the selected "Mode") and also updates the demo environment's current color mode.