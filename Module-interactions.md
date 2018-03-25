> One-Nexus modules do *not* require React for interactions

A module interaction is when a module changes state or appearance based on a user interaction (most common being when a user `clicks` something).

Many One-Nexus modules do not have any interactions, but for those that do, they are defined in the module's JS file (e.g. [ui/modules/accordion/accordion.js](#TODO)).

### Adding interactions to a module

Looking at the below stripped down example of the JS file for the `accordion` module, it can be seen that the interactions are attached to the module's `exports` object; so to add a new interaction you can add a new function to the module's exports containing your interaction's logic.

> To allow the interaction to be dynamically available in the module's corresponding `.jsx` file, the logic should exist in a function outside of the main module's function

```js
import * as UI from '../../../ui';
import defaults from './accordion.json';

function accordion(custom) {

    const TARGET = UI.getTarget('accordion', defaults, custom);

    UI.Synergy(TARGET, (accordion, options) => {

        ...

        exports.open = target => toggle(target, 'open', UI.Synergy(TARGET).query, options);
        exports.close = target => toggle(target, 'close', UI.Synergy(TARGET).query, options);
        exports.toggle = target => toggle(target, false, UI.Synergy(TARGET).query, options);

    }, defaults, custom, UI.evalConfig);

    UI.config.accordion = UI.parse(defaults.accordion, custom);

    return exports;
}

function toggle(params) {
   ...
}
```

### Window.document

If you are not using React, you can call any module interaction anytime after the DOM has loaded using `UI[module]()[interaction](params)` (e.g. `UI.accordion().toggle(params)`).

### React

```jsx
import defaults from './accordion.json';

export default class Accordion extends React.Component {
    // Methods
    toggle() {}

    render() {
        return (
            <Module {...this.props}>
                {this.props.panels.map(({title, content, active}, index) => (
                    <Component name='section' key={index}>
                        <Component name='title' onClick={this.toggle}>
                            ...
                        </Component>
                        <Component name='content'>{content}</Component>
                    </Component>
                ))}
            </Module>
        )
    }
}

Accordion.defaultProps = {
    name: defaults.accordion.name
};
```