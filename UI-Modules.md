A module is a UI element which can be comprised of a `.scss` file, `.js` file and `.json` file, which can be imported into themes and configured by a theme.json file. Modules can have modifier variants as well as child components which can also have modifiers.

Each module has a _private_ and _public_ name. The _private_ name is unconfigurable once defined (naturally you can always rename the definition) and used internally to access the module and its configuration, and to call the module itself. The _public_ name is used in the HTML (and hence CSS), and is configurable.

All available modlues are located within the `assets/modules/` directory. One-Nexus splits the modules up into the following categories:

* Elements
* Objects
* Utilities

### Elements

_Elements_ are the more abstract UI modules which serve no set purpose or function.

* [Accordions](https://github.com/esr360/One-Nexus/tree/master/src/modules/elements/accordions)
* [Alert-Bars](https://github.com/esr360/One-Nexus/tree/master/src/modules/elements/alert-bars)
* [Blockquotes](https://github.com/esr360/One-Nexus/tree/master/src/modules/elements/blockquotes)
* [Buttons](https://github.com/esr360/One-Nexus/tree/master/src/modules/elements/buttons)
* [Carousels](https://github.com/esr360/One-Nexus/tree/master/src/modules/elements/carousels)
* [Forms](https://github.com/esr360/One-Nexus/tree/master/src/modules/elements/forms)
* [Headings](https://github.com/esr360/One-Nexus/tree/master/src/modules/elements/headings)
* [Images](https://github.com/esr360/One-Nexus/tree/master/src/modules/elements/images)
* [Lists](https://github.com/esr360/One-Nexus/tree/master/src/modules/elements/lists)
* [Modals](https://github.com/esr360/One-Nexus/tree/master/src/modules/elements/modals)
* [Progress-Bars](https://github.com/esr360/One-Nexus/tree/master/src/modules/elements/progress-bars)
* [Tables](https://github.com/esr360/One-Nexus/tree/master/src/modules/elements/tables)
* [Tabs](https://github.com/esr360/One-Nexus/tree/master/src/modules/elements/tabs)
* [Tooltips](https://github.com/esr360/One-Nexus/tree/master/src/modules/elements/tooltips)
* [Wells](https://github.com/esr360/One-Nexus/tree/master/src/modules/elements/wells)

### Objects

_Objects_ are the larger and more specific modules which generally serve a set function.

* [Billboard](https://github.com/esr360/One-Nexus/tree/master/src/modules/objects/billboard)
* [Breadcrumb](https://github.com/esr360/One-Nexus/tree/master/src/modules/objects/breadcrumb)
* [Dropdown](https://github.com/esr360/One-Nexus/tree/master/src/modules/objects/dropdown)
* [Footer](https://github.com/esr360/One-Nexus/tree/master/src/modules/objects/footer)
* [Google-Map](https://github.com/esr360/One-Nexus/tree/master/src/modules/objects/google-map)
* [Header](https://github.com/esr360/One-Nexus/tree/master/src/modules/objects/header)
* [Logo](https://github.com/esr360/One-Nexus/tree/master/src/modules/objects/logo)
* [Navigation](https://github.com/esr360/One-Nexus/tree/master/src/modules/objects/navigation)
* [Preloader](https://github.com/esr360/One-Nexus/tree/master/src/modules/objects/preloader)
* [Scroll-Top](https://github.com/esr360/One-Nexus/tree/master/src/modules/objects/scrollt-top)
* [Search](https://github.com/esr360/One-Nexus/tree/master/src/modules/objects/search)
* [Side-Nav](https://github.com/esr360/One-Nexus/tree/master/src/modules/objects/side-nav)
* [Overlay](https://github.com/esr360/One-Nexus/tree/master/src/modules/objects/overlay)

### Utilities

_Utilities_ are everything else; modules which serve to ehance and compliment the other modules.

* [Colors](https://github.com/esr360/One-Nexus/tree/master/src/modules/utilities/colors)
* [Container](https://github.com/esr360/One-Nexus/tree/master/src/modules/utilities/container)
* [Core](https://github.com/esr360/One-Nexus/tree/master/src/modules/utilities/core)
* [Grid](https://github.com/esr360/One-Nexus/tree/master/src/modules/utilities/grid)
* [Helpers](https://github.com/esr360/One-Nexus/tree/master/src/modules/utilities/helpers)
* [Print](https://github.com/esr360/One-Nexus/tree/master/src/modules/utilities/print)
* [Typography](https://github.com/esr360/One-Nexus/tree/master/src/modules/utilities/typography)