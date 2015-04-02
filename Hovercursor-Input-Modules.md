Hovercursor currently offers two input modules. The "Supported Cursor Types" sections show [`CursorType`](../blob/master/Core/Solution/Hover.Common/Input/CursorType.cs) values.


---
### Leap

The `Leap` input module places cursors at the fingertips and/or palm-center of either hand.

- **Assembly**: `Hover.Cursor.Input.Leap.dll`
- **Hardware**: [Leap Motion](http://www.leapmotion.com) controller
- **Integration**: [View instructions](Hovercursor Integration#leap)
- **Source**: [View source](../tree/master/Core/Solution/Hover.Cursor.Input.Leap)
- **Supported Cursor Types**: 
    - `LeftPalm` / `RightPalm`
    - `LeftThumb` / `RightThumb`
    - `LeftIndex` / `RightIndex`
    - `LeftMiddle` / `RightMiddle`
    - `LeftRing` / `RightRing`
    - `LeftPinky` / `RightPinky`

---
### Look

The `Look` input module places a cursor based on the a `Transform` that represents the direction of the camera. For a VR headset, this is typically a GameObject oriented between the left/right cameras. The cursor position is placed at the intersection of the line-of-sight (a ray with a forward direction `(0, 0, 1)`, relative to the provided `Transform`) and with the nearest **Hover VR** interface plane.

- **Assembly**: `Hover.Cursor.Input.Look.dll`
- **Hardware**: No specific requirements; works well with [Oculus Rift](https://www.oculus.com/) headset
- **Integration**: [View instructions](Hovercursor Integration#look)
- **Source**: [View source](../tree/master/Core/Solution/Hover.Cursor.Input.Look)
- **Supported Cursor Types**: 
    - `Look`