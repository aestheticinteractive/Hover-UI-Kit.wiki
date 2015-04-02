# Hover VR Interface Kit

The user interfaces included the **Hover VR** project are built for use in virtual reality environments, with three-dimensional input from devices like the Leap Motion controller. They are available as open-source developer tools (please read the [license details](License Details)) for a wide range of use cases, and provide extensive out-of-the-box customization.

---
### Projects

Visit the project overview pages to learn more:

|Project|Description|
|:---|:---|
|**[Hovercursor](Hovercursor)**|Provides cursor-related functionality for all other projects.|
|**[Hovercast](Hovercast)**|An arc-shaped, hand-attached, hierarchical menu interface.|
|**[Hoverboard](Hoverboard)**|A general-use interface for attaching buttons to 3D planes.|

---
### Themes

The projects in the **Hover VR** family share various common themes.

#### Hover

The hover action is the key interaction element for all **Hover VR** interfaces. A hover begins when the cursor (for example, a finger-tip) moves toward an item. Once the cursor moves within the item's selection threshold, a timer begins. If the cursor stays within the selection threshold for the duration of that timer, a selection event occurs.

As described in the sections below, hover actions strongly encourage the use of visual indicators, and make it  possible simplify the three-dimensional input requirements.

#### Visual Indicators

All **Hover VR** interfaces make use of visual indicators to communicate important information to the user. Visual indicators help the user understand where they are in 3D space, their relative location/distance to an object, their progress for an action or gesture, etc.

Visual indicators offer several other important benefits. In many cases, the indicators communicate that an item is interactive whenever the user moves their hand/input near to it. In general, visual indicators help the user discover functionality, which reduces the learning curve and improves overall usability.

#### Simple Input

The interfaces in the **Hover VR** family aim to use the simplest, most reliable input methods. This is vital for the current state of three-dimensional input devices, where the quality of motion tracking can vary greatly based on a variety of factors (both within the computer, and within the user's real-life environment). Simple input methods like the "hover" action (which only requires one point to move near another point) helps to compensate for potentially unpredictable and inaccurate tracking results.

Another consideration is that three-dimensional input devices are new and unfamiliar to many users. To complicate this, there are infinite movements, gestures, speeds, and actions the user can perform with their hands and/or three-dimensional input device. Given a lack of standard gestures, and the wide variability in which the user might perform them, it is vital to simplify input for general-use scenarios.