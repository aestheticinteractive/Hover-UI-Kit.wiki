Hovercast currently offers one input module.


---
### Leap

The `Leap` input module places the menu interface via the position and orientation of the hand's palm. The menu can be attached to either the left or right hand. Position of individual fingers has a slight impact upon the orientation of the menu. The menu's opacity and availability is determined by the palm's orientation -- the opacity increases as the orientation approaches the configurable "Active Palm Direction".

- **Assembly**: `Hover.Cast.Input.Leap.dll`
- **Hardware**: [Leap Motion](http://www.leapmotion.com) controller
- **Integration**: [View instructions](Hovercast Integration#leap)
- **Source**: [View source](../tree/master/Core/Solution/Hover.Cast.Input.Leap)
- **Hovercursor**:
    - Cursor(s) become inactive when the menu interface is not available.
    - The hand-attached menu interface represents one interaction plane.
    - The requested cursor types are only applied to the non-menu hand.