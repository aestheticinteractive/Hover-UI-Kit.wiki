![Loading animation...](http://www.aestheticinteractive.com/hover/cursor/Hovercursor-Main-640.gif)

#### Standardized cursor functionality for all Hover VR interfaces. 

**[Read the integration guide to get started >](Hovercursor Integration)**

Hovercursor is a central part of the **Hover VR** project, providing all interfaces with standardized cursor functionality, features, and visual indicators. Each interface independently specifies which "cursor points" to use. The interface can select one or more points (e.g. finger, thumb, palm, the "look" ray, etc.), and can even select different points for each input side (e.g. left/right hand).

Each interface (like Hovercast and Hoverboard) registers its own [`IHovercursorDelegate`](../blob/master/Core/Solution/Hover.Cursor/State/IHovercursorDelegate.cs) via the [`HovercursorState.AddDelegate()`](../blob/master/Core/Solution/Hover.Cursor/State/HovercursorState.cs#L109) method. This delegate tells Hovercursor about the interface's cursor type requirements, current state, active items, and active interaction planes.