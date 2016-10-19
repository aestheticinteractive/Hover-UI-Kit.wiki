It is possible to use **Hover UI Kit** without an input module. This is often useful for testing and debugging.

#### Transforms

Without an input module installed, you are free to control the cursors manually. You can move each cursor via its transform, and adjust its behavior via component properties (in the Unity inspector). See the [Cursors](Hover2-Cursors) page to learn more.

#### Debugging Spheres

By dfault, each cursor in the [HoverManagers prefab](Hover2-HoverManagers-Prefab) contains a sphere mesh and a disabled `MeshRenderer` component. Enabling a cursor's `MeshRenderer` component makes its sphere mesh visible, allowing you to quickly and easily select the cursor via the Unity "Game" view.