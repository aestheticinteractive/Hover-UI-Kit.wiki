### 1. Licensing

Please be sure to review the [licensing details](https://github.com/aestheticinteractive/Hover-VR-Interface-Kit/wiki/Licensing%20Details) for the **Hover VR** project. There are some scenarios where usage is free, some where usage requires permission, and others which require a formal/paid licensing agreement. In any case, don't hesitate to [email the developer](mailto:hover@aestheticinteractive.com) about your project and usage ideas!

---
### 2a. Release Builds

Using a pre-packaged **Hover VR** build is the recommended way to get started. Download the `.unitypackage` file provided in the [latest release build](https://github.com/aestheticinteractive/Hover-VR-Interface-Kit/releases), and import this package into your Unity project. 

With a release build, **you will not need any files from the code repository**. Almost all of the code in the repository is compiled into the Hover VR `.dll` files that get placed in the `/Assets/Plugins` folder.

---
### 2b. Custom Builds

In the event that you need to create a custom build, note that **Hover VR** has a project structure that may be different than you are expecting. The files in the [`/Core`](https://github.com/aestheticinteractive/Hover-VR-Interface-Kit/tree/master/Core) folder are all meant to be loaded/compiled as a Visual Studio (or MonoDevelop) solution. When the projects in this solution are compiled, it creates the `.dll` files that a Unity project can use.

Please note that the nature of the **Hover VR** license requires any changes to the code repository to be released as open-source with a compatible license.

---
### 3. External Dependencies

The **Hover VR** project offers various "input modules" for particular devices. It is safe to delete any `.dll` files (in the `/Assets/Plugins` folder) that are not necessary for your project's needs. These input module are named with the format `Hover.[Common|Cursor|Cast|Board].Input.[Device name].dll`.

At the moment, the **Hover VR** project is not dependent upon any specific VR headset. Scenarios like the "Look" input module only require a reference the headset's `Transform`.

Of course, be sure to include the Assets/SDK for any VR or 3D input devices that your project requires. These files are not included in the **Hover VR** release builds.

---
### 4. Integration

Each interface project within **Hover VR** has its own detailed integration instructions:

- [Hovercursor Integration](Hovercursor Integration)
- [Hovercast Integration](Hovercast Integration)
- [Hoverboard Integration](Hoverboard Integration)

---
### 5. Examples

There are [several demo scenes](https://github.com/aestheticinteractive/Hover-VR-Interface-Kit/tree/master/Unity/Assets/Hover/Demo) available in the **Hover VR** code repository. These scenes cover a variety of scenarios for each of the different interface projects. In addition to the basic "test" scenes, the more complex scenes from the Hovercast and Hoverboard demos (and demo videos) are also available.