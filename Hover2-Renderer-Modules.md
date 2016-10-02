A renderer module provides components and prefabs for drawing [items](Hover2-Items) and [cursors](Hover2-Cursors) (and sometimes, entire [interface modules](Hover2-Interface-Modules)) with a particular visual style. 




## Overview

#### Components

The module's components are responsible for controlling any custom meshes, colors, transitions, animations, or other effects. These components typically customize the standard renderer-related graphics, but may also implement entirely new visuals or behaviors.

#### Prefabs

Each renderer module also provides various prefabs. Each prefab represents a complete "renderer unit" for a particular element, pre-configured with all the components and structures needed for visualizing that element. 

Renderer module prefab names use the format: _Hover{Module}{Element}{Shape}Renderer-{Style}_. For example, the "Alpha" module's prefab for an arc-shaped button, in its default style, would use the name "HoverAlphaButtonArcRenderer-Default". The available element types are Button, Slider, Cursor, and Idle. Most renderer modules provide only a default style, but the developer can create new prefabs with their own style variations.

#### Element Updaters

The item and cursor ["updater" components](Hover2-Renderers#updaters) provide properties for specifying these prefabs, and the "updater" immediately instantiates the prefab (maintaining the prefab reference) into the scene. Once the prefab is placed into the scene, it can be modified individually (for example, a particular button may need a red background).




## Modules

#### Alpha

TODO

Located in the `/Assets/Hover/RendererModules/Alpha` folder.

#### Opaque

TODO

Located in the `/Assets/Hover/RendererModules/Opaque` folder.