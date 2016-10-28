Virtual reality (VR) or augmented reality (AR) applications must provide ways for users to interact -- to select items, to move them, to modify them, to trigger actions, to control their virtual world. The user experience (UX) can become increasingly complex as new features are introduced, leading to a long list of application-specific interactions that can conflict with each other and can be difficult for users to learn. 

**Hover UI Kit** is built to solve this problem. It is a tool for creating beautiful, customizable, dynamic user interfaces. All interface interactions utilize a simple and consistent mechanism -- the "hover" -- which users can perform with any 3D input device. These interfaces are designed specifically for VR/AR applications, addressing the complex UX challenges of these immersive environments. 

[[Images/InterfaceModule-Hovercast-LeapMotion.gif|alt=Hovercast with Leap Motion]]
:camera: _Using the Hovercast interface with Leap Motion hands_



# Overview

#### TL;DR

**Hover UI Kit** uses 3D [cursors](Hover2-Cursors) to interact with button and slider [items](Hover2-Items). It includes support for any [3D input device](Hover2-Input-Modules), completely customizable [item and cursor visuals](Hover2-Renderers), several pre-built [interface concepts](Hover2-Interface-Modules), and [layout systems](Hover2-Layouts) for each item shape. [**Get started>**](Hover2-Getting-Started)

#### Author

This project is designed and implemented by Zach Kinstner ([Twitter](http://twitter.com/zachkinstner), [YouTube](http://youtube.com/aestheticinteractive/videos), [GitHub](http://github.com/zachkinstner), [email](mailto:hover@aestheticinteractive.com)). Zach's work combines the worlds of software, design, interaction, and user experience. He has provided consulting services via [Aesthetic Interactive](http://aestheticinteractive.com) since 2007, specializing in VR/AR experiences since 2014.

#### Cursors

TODO [**Cursors>**](Hover2-Cursors)

#### Items

TODO [**Items>**](Hover2-Items)

#### Renderers

TODO [**Renderers>**](Hover2-Renderers)

#### Layouts

TODO [**Layouts>**](Hover2-Layouts)



# Interaction

#### Input Modules

TODO [**Input Modules>**](Hover2-Input-Modules)

#### Interface Modules

TODO [**Interface Modules>**](Hover2-Interface-Modules)

#### Themes

The interactions in **Hover UI Kit** are designed to be simple, easy to discover, easy to learn, and easy to perform. They strive to be consistent across different usage scenarios, application types, and 3D input devices. [**Themes>**](Hover2-Themes)

#### Familiar vs. Abstract

Designing interactions for a VR/AR application can be very challenging, and this process almost always requires a balance between the _familiar_ and the _abstract_. Developers and designers must consider solutions in the context of each application's purpose, genre, audience, user experience, and technical limitations.

||Familiar|Abstract|
|:---|:---|:---|
|Traits|Realistic, physical, specialized|Condensed, symbolic, standardized|
|Benefits|Reduces learning curves<br/>Increases intuitiveness<br/>Feels "natural"|Improves efficiency<br/>Bypasses physical limitations<br/>Feels "powerful"|
|Experience|Increased user motion<br/>Physical affordances<br/>Direct/manual interaction<br/>Flatter/simpler organizations<br/>One-to-one ratio with real world|Minimal user motion<br/>Dynamic audio/visual affordances<br/>Indirect/conceptual interaction<br/>Hierarchical/complex organizations<br/>Multiplied effect over real world|

As a standardized interface system, meant for consistent usage across any scenario, **Hover UI Kit** tends toward the _abstract_ side of this spectrum. There is an element of the _familiar_, of course, with the touch-like "hover" interaction to select items, and visual feedback to make interactions discoverable and intuitive.

Consider a "desk" application as an example. Its core interactions are highly _familiar_: grab the coffee mug to move it, lift a book's cover to open it, hold a pen to draw with it, and so on. Instead of complicating these core interactions, additional features and controls are added via **Hover UI Kit** interfaces. These non-core interactions are mostly _abstract_: save and load desk layouts, change the color and size of any item, choose the weather outside, choose the room's decor, search for a particular email, and so on.