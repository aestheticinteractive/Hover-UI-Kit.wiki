Layouts provide an automatic way to arrange [items](Hover2-Items]. There are various shapes and patterns available, with configurable settings for each. Layouts can be nested within each other, allowing for complex (and sometimes, mixed-shape) arrangements.

The layout system is calculated in a top-down manner, using relative sizes to arrange, resize, pad, and offset items (or child layouts). In both the Unity editor and at runtime, layouts are immediately responsive and reactive to size and settings changes. This is especially helpful in the Unity editor, allowing for precise layout adjustments at design-time.




## Layout Overview

#### Relative Sizes

A "relative sizer" component can adjust an element's size within a layout. The term "size" may mean different things based on the layout's shape. There are two scenarios that occur.

In the basic scenario, the relative size is a multiplier for the element's original size. For example, an element in a vertical row, given a relative width of 2, will be sized using 200% of its original width.

A more complex scenario occurs when the adjusted size affects the "axis" of the layout's arrangement (the element's width within a horizontal row, the element's arc of an element within a radial row, etc.). In this scenario, the layout compares the relative sizes of all its child elements, and divides the space along its "axis" accordingly. For example, a horizontal row has four elements, given relative widths of 4, 1, 1, and 2. By comparing these sizes against the sum, the layout calculates element widths of 50%, 12.5%, 12.5%, and 25%, respectively.

#### Relative Offsets

A "relative sizer" component can offset an element's position within a layout. The term "offset" may mean different things based on the layout's shape.

In all scenarios, the relative offset value acts a multiplier. The actual offset applied to an element is equal to its relative offset multiplied by its relevant "size" value. For example, an "X" offset of 0.5 will shift the element by 50% of its width to the right. An "X" offset of -2 will shift the element by 200% of its width to the left.

#### Nested Layouts

All layouts can contain child layouts of the same shape. A parent layout can contain a mix of items and child layouts. From the parent layout's perspective, the children are all the same (they all implement the same "layoutable" interface).

In some scenarios, a parent layout can support a child layout of a different shape. Each shape defines its own rules for fitting itself within a different parent shape. For example, when an arc-shaped item or layout is placed within a rectangular-shaped layout, the arc is treated as a full circle, sized to fit as large as possible, and centered within the rectangular space.




## Rectangular-Shaped Layouts

Rectangular-shaped layouts (which use "Rect" in their component names) always form a horizontal or vertical row. These can be nested together to form grids and other more complex layouts.

#### Rect Row

The [`HoverLayoutRectRow`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_core_1_1_layouts_1_1_rect_1_1_hover_layout_rect_row.html) component is responsible for creating horizontal or vertical row arrangements. It can contain and arrange any GameObject with a component that implements [`ILayoutableRect`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/interface_hover_1_1_core_1_1_layouts_1_1_rect_1_1_i_layoutable_rect.html). This includes the `HoverLayoutRectRow` component itself, allowing for nested rectangular-shaped layouts.

This component has several properties:

- The "Arrangement" property specifies whether a row should flow from the right or left (for horizontal rows) or flow from the top or bottom (for vertical rows).
- The "SizeX" and "SizeY" property specifies the horizontal and vertical size (respectively) of the layout. For nested layouts, this property is always controlled by the parent layout component.
- The "Outer Padding" property adds a gap between the outer bounds of the layout and the entire row. This does not increase the size of the layout. Instead, it reduces the amount of space available for the row elements.
- The "Inner Padding" property adds a gap between each element of the row.

#### Rect Relative Sizer

The [`HoverLayoutRectRelativeSizer`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_core_1_1_layouts_1_1_rect_1_1_hover_layout_rect_relative_sizer.html) component is responsible for adjusting the size and position of an element within a layout.

This component has several properties:

- TODO: make this like the "arc" relative sizer
- The "Relative Size X" property (when used inside a horizontal row layout) and the "Relative Size Y" property (when used inside a vertical layout) specify the amount of space the element should consume, relative to its siblings. For example, a horizontal row has four items, with relative sizes 4, 1, 1, and 2. The sum of these sizes is 8, so the percentage widths (relative size divided by the sum) of row elements will be 50%, 12.5%, 12.5%, and 25%.
- The "Relative Size X" property (when used inside a _vertical_ row layout) and the "Relative Size Y" property (when used inside a _horizontal_ layout) function as a multiplier for their original size.
- The "Relative Position Offset X" and "Relative Position Offset Y" properties specify the amount to offset the element within the layout. These values are relative to the full width (for "Offset X") or full height (for "Offset Y") of the element. For example, an "X" offset of 0.5 will shift the element by 50% of its width to the right. An "X" offset of -2 will shift the element by 200% of its width to the left.




## Arc-Shaped Layouts

Arc-shaped layouts (which use "Arc" in their component names) always form a radial/circular pattern. There are two main types of arc-shaped layouts, called a "row" and a "stack". These can both be nested together to form complex radial layouts.

#### Arc Row

The [`HoverLayoutArcRow`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_core_1_1_layouts_1_1_arc_1_1_hover_layout_arc_row.html) component is responsible for creating radial row arrangements, which divides elements via degrees. Each element in the layout receives a "slice" of the layout's available arc. This layout can contain and arrange any GameObject with a component that implements [`ILayoutableArc`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/interface_hover_1_1_core_1_1_layouts_1_1_arc_1_1_i_layoutable_arc.html). This includes both `HoverLayoutArcRow` and `HoverLayoutArcStack` components, allowing for nested radial layouts.

This component has several properties:

- TODO

#### Arc Stack

The [`HoverLayoutArcStack`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_core_1_1_layouts_1_1_arc_1_1_hover_layout_arc_stack.html) component is responsible for creating radial stack arrangements, which divides elements via radius. Each element in the layout receives a "slice" of the layout's available thickness. This layout can contain and arrange any GameObject with a component that implements [`ILayoutableArc`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/interface_hover_1_1_core_1_1_layouts_1_1_arc_1_1_i_layoutable_arc.html). This includes both `HoverLayoutArcStack` and `HoverLayoutArcRow` components, allowing for nested radial layouts.

This component has several properties:

- TODO

#### Arc Relative Sizer

The [`HoverLayoutArcRelativeSizer`](http://aestheticinteractive.github.io/Hover-VR-Interface-Kit/html/class_hover_1_1_core_1_1_layouts_1_1_arc_1_1_hover_layout_arc_relative_sizer.html) component is responsible for adjusting the thickness, angle, and position of an element within a layout.

This component has several properties, which behave differently for:

- The "Relative Thickness" property specifies how thick (the distance between the arc's inner and outer radius) the element should be within the layout:
-- Within `HoverLayoutArcRow`, this is a multiplier for the element's original thickness.
-- Within `HoverLayoutArcStack`, this is weighted against the relative thicknesses of its siblings.
- The "Relative Arc Degrees" property specifies how broad (the amount of degrees the arc spans) the element should be within the layout:
-- Within `HoverLayoutArcRow`, this is weighted against the relative arc degrees of its siblings.
-- Within `HoverLayoutArcStack`, this is a multiplier for the element's original arc degrees.
- The "Relative Radius Offset" property shifts the element's inner radius, inward or outward, by an amount relative to the thickness of the element.
- The "Relative Start Degree Offset" property rotates the element, clockwise or counterclockwise, by an amount relative to the arc degrees of the element.
