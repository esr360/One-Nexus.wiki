A module is a UI element which can be comprised of a `.scss` file, `.js` file and `.json` file, which can be imported into themes and configured by a theme.json file. Modules can have modifier variants as well as child components which can also have modifiers.

Each module has a _private_ and _public_ name. The _private_ name is unconfigurable once defined (naturally you can always rename the definition) and used internally to access the module and its configuration, and to call the module itself. The _public_ name is used in the HTML (and hence CSS), and is configurable.

All available modlues are located within the `assets/modules/` directory. One-Nexus splits the modules up into the following categories:

* Elements
* Objects
* Utilities

### Elements

_Elements_ are the more abstract UI modules which serve no set purpose or function.

* [Accordions](#TODO)
* [Alert-Bars](#TODO)
* [Blockquotes](#TODO)
* [Buttons](#TODO)
* [Carousels](#TODO)
* [Forms](#TODO)
* [Headings](#TODO)
* [Images](#TODO)
* [Lists](#TODO)
* [Modals](#TODO)
* [Progress-Bars](#TODO)
* [Tables](#TODO)
* [Tabs](#TODO)
* [Tooltips](#TODO)
* [Wells](#TODO)

### Objects

_Objects_ are the larger and more specific modules which generally serve a set function.

* [Billboard](#TODO)
* [Breadcrumb](#TODO)
* [Dropdown](#TODO)
* [Footer](#TODO)
* [Google-Map](#TODO)
* [Header](#TODO)
* [Logo](#TODO)
* [Navigation](#TODO)
* [Preloader](#TODO)
* [Scroll-Top](#TODO)
* [Search](#TODO)
* [Side-Nav](#TODO)
* [Overlay](#TODO)

### Utilities

_Utilities_ are everything else; modules which serve to ehance and compliment the other modules.

* [Colors](#TODO)
* [Container](#TODO)
* [Core](#TODO)
* [Grid](#TODO)
* [Helpers](#TODO)
* [Print](#TODO)
* [Typoraphy](#TODO)