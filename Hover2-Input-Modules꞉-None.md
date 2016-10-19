It is possible to use **Hover UI Kit** without an input module. This is often useful for testing and debugging.

#### Transforms

[[Images/InputModule-None-Transforms.gif|alt=Cursor Transforms]]
:camera: _Moving and rotating the cursors via transforms_

Without an input module installed, you are free to control the cursors manually. You can move each cursor via its transform, and adjust its behavior via component properties (in the Unity inspector). See the [Cursors](Hover2-Cursors) page to learn more.

In the animation above, note that the white rings are cursor renderers. These renderers are separate objects that follow the cursor transform; they are not applied directly to (or as a child of) the cursor objects.

#### Debugging Spheres

[[Images/InputModule-None-Debugging.gif|alt=Cursor Debugging]]
:camera: _Enabling the cursor's debugging sphere for easier selection_

By d3fault, each cursor in the [HoverManagers prefab](Hover2-HoverManagers-Prefab) contains a sphere mesh and a disabled `MeshRenderer` component. Enabling a cursor's `MeshRenderer` component makes its sphere mesh visible, allowing you to quickly and easily select the cursor via the Unity "Game" view.