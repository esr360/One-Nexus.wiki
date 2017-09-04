This section will introduce One-Nexus and explain how it is architectured and structured, walking through each of the significant files and directories which come included as part of One-Nexus.

### Architecture Overview

There are three distinct layers to the One-Nexus architecture: the `app` layer, the `theme` layer and the `module` layer. 

The `app` layer is the _nexus_ of the project; all modules, tools and utilities are imported and all global functions are called. Anything at this level will be exposed to all themes and modules.

The second layer is the `theme` layer; a theme will import the `app` layer and then include whatever modules and utilities are required by the theme, passing any custom theme configuration as required.

The final layer is the `module` layer. Modules are configurable components - they are imported in the `app` layer and included in the `theme` layer as required.

The One-Nexus layers can be visually represented by the following ~~graphic~~ work of art (_please direct all graphic complaints to my employer then maybe they will get me a copy of Photoshop_):

<img src="https://raw.githubusercontent.com/esr360/One-Nexus/master/assets/images/one-nexus-infograph.jpg" width="600">

Once the One-Nexus app is compiled, the end result will be an amalgamation of modules in the form of a single `js` and `css` file.

To take a bottom-up approach to introducing One-Nexus, let's start with the end result; an `app.js` file and an `app.css` file. Together, these assets form a _theme_. Let's call our theme 'One-Nexus'. So the file structure of the end result would look someting like:

```
|-- dist
|   |-- assets
|   |   |-- themes
|   |   |   |-- One-Nexus
|   |   |   |   |-- app.css
|   |   |   |   |-- app.js
```

Each respective asset is generated from a single source file. In the above example, these files would be located in the `src/assets/themes/One-Nexus/` directory:

```
|-- src
|   |-- assets
|   |   |-- themes
|   |   |   |-- One-Nexus
|   |   |   |   |-- config.json
|   |   |   |   |-- One-Nexus.js
|   |   |   |   |-- One-Nexus.scss
```

So `One-Nexus.scss` is sent to the Sass compiler to create `app.css`, and likewise for `One-Nexus.js` and `app.js`. Notice the `config.json` file above - this is where any custom configuration for the UI modules will be stored, effectively acting as the source of your project's UI configuration - this will be addressed in more detail later.

One-Nexus is built using the [Synergy](https://github.com/esr360/Synergy) framework, which provides the functionality for configurable modules.

> Read the [Synergy Documentation](https://github.com/esr360/Synergy) to learn more about modules and how to configure them

`One-Nexus.js` and `One-Nexus.scss` are where modules are included. This makes it easy to only include the modules you need in your theme, as well as allowing you to create different themes with different modules. See below how modules are included:

#### Inside One-Nexus.js

```js
import * as app from '../../app';
import config from './config.json';

app.theme = config.app;

app.accordion();
app.carousel();
...
```

#### Inside One-Nexus.scss

```scss
@import '../../app';
@import './config.json';

@include accordion();
@include carousel();
...
```

The list of modules available to include is determine by `_app.scss` and `app.js`, located in the `src/assets` directory:

```
|-- src
|   |-- assets
|   |   |-- themes
|   |   |-- _app.scss
|   |   |-- app.js
```

Looking inside `_app.scss` and `app.js`, we can see how the available modules to include are imported:

#### Inside _app.scss

```scss
@import 'modules/elements/accordions/accordions';
@import 'modules/elements/carousels/carousels';
...
```

#### Inside app.js

```js
import { accordion } from './modules/elements/accordions/accordions';
import { carousel  } from './modules/elements/carousels/carousels';
...

export { accordion, carousel, ... }
```

Taking into account the above `accordions` and `carousels` modules, the project structure now looks like this:

```
|-- src
|   |-- assets
|   |   |-- modules
|   |   |   |-- elements
|   |   |   |   |-- accordions
|   |   |   |   |-- carousels
|   |   |-- themes
|   |   |   |-- One-Nexus
|   |   |   |   |-- config.json
|   |   |   |   |-- One-Nexus.js
|   |   |   |   |-- One-Nexus.scss
```

Looking inside the `accordions` directory, we can see all the files which comprise a module:

```
|-- src
|   |-- assets
|   |   |-- modules
|   |   |   |-- elements
|   |   |   |   |-- accordions
|   |   |   |   |   |-- _accordions.scss
|   |   |   |   |   |-- accordions.js
|   |   |   |   |   |-- accordions.json
|   |   |   |   |   |-- README.md
|   |   |-- themes
```

Default configuration for the module is stored within `accordions.json`:

```js
{
    "accordions": {
        "name": "accordion",
        "icon": {
            ...
        },
        "section": {
            ...
        },
        "title": {
            ...
        },
        ...
    }
}
```

A module's default configuration value can be overwritten on the _theme_ level by passing the value to `src/assets/themes/One-Nexus/config.json`:

```json
{
    "app": {
        "accordions": {
            "title": {
                "color": "red",
                "active": {
                    "color": "pink"
                }
            },
            "activeClass": "isActive",
        },
    }
}
```

When your app re-compiles, the above values will be used instead of the default ones. This allows you to leave all source code untouched whilst providing the ability to generate completely different production code.