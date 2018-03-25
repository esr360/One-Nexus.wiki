> One-Nexus modules do *not* require React for interactions

A module interaction is when a module changes state or appearance based on a user interaction (most common being when a user `clicks` something).

Many One-Nexus modules do not have any interactions, but for those that do, they are defined in the module's JS file (e.g. [ui/modules/accordion/accordion.js](#TODO)).

### Window.document

If you are not using React, you can call any module interaction anytime after the DOM has loaded using `UI[module][interaction](params)` (e.g. `UI.accordion.toggle(params)`).

### React