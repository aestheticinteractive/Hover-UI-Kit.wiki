## Releases

Hover UI Kit v2.0 is not released yet, but will soon be available to developers as an "alpha" release. The project is functionally ready to go, but it may be difficult to use until proper documentation is ready. For those that want to get started anyway, the `master` branch contains the latest v2.0 code and assets.

## Packages

Releases are structured as collection of packages, meant to be imported and used within a Unity project. The **Core** package contains all of the essentials, including some of the most common modules. This core import can be extended by importing additional **Module** packages (or creating custom ones).

|Package|Description|Imported To Folder|
|:---|:---|:---|
|**Core**|This package contains the essential code, assets, and modules needed to use Hover UI Kit.|`/Assets/Hover`|
|**InputModules**|Each package contains support for a particular input device.|`/Assets/Hover/InputModules/X` ("X" is the input device's name)|
|**InterfaceModules**|Each package contains functionality for particular type of interface. The **Core** package includes several of the most common interface modules.|`/Assets/Hover/InterfaceModules/X` ("X" is the interface's name)|
|**RendererModules**|Each package contains code and assets for particular style of renderer (which controls the graphics for items and cursors). The **Core** package includes several of the most common renderer modules.|`/Assets/Hover/RendererModules/X` ("X" is the renderer style's name)|
|**Examples**|This package contains several scenes that demonstrate Hover UI Kit features. Some example scenes may require the use of specific modules.|`/Assets/HoverExamples`|
