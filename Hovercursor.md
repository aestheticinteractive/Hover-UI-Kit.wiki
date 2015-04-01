![Loading animation...](http://www.aestheticinteractive.com/hover/cursor/Hovercursor-Main-640.gif)


#### Hovercursor provides cursor functionality for all of the Hover VR interfaces. 

Each interface (like Hovercast and Hoverboard) registers its own [`IHovercursorDelegate`](../blob/master/Core/Solution/Hover.Cursor/State/IHovercursorDelegate.cs) via the [`HovercursorState.AddDelegate()`](../blob/master/Core/Solution/Hover.Cursor/State/HovercursorState.cs#L109) method. This delegate tells Hovercursor about the interface's cursor type requirements, current state, active items, and active interaction planes.