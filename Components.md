One-Nexus modules follow the naming convention `module_component-modifier`, and are created using [Synergy](https://github.com/esr360/Synergy).

### HTML

```html
<div class="myModule">
    <div class="myModule_myComponent'>...</div>
</div>
```

### React

> [More info](https://github.com/esr360/Synergy/wiki/Render-Components)

```jsx
<Module name='myModule'>
    <Component name='myComponent'>...</Component>
</Module>
```

#### Custom module name

> Set an alternative module name for a Component

```jsx
<Module name='myModule'>
    <Component module='fooBar' name='myComponent'>...</Component>
</Module>
```

##### Output

```html
<div class="myModule">
    <div class="fooBar_myComponent'>...</div>
</div>
```

### Sass

> [More info](https://github.com/esr360/Synergy/wiki/Sass-Mixin-–-Component)

```scss
@include module('myModule') {
    @include component('myComponent') {
        ...
    }
}
```

```scss
@include module('myModule', (
    component('myComponent'): (
        ...
    )
));
```

##### Output

```css
.myModule_myComponent, [class*="myModule_myComponent-"] {
    ...
}
```

### JavaScript

> [More info](https://github.com/esr360/Synergy/wiki/JavaScript#method---componentcomponent-operator)

```js
Synergy('myModule', myModule => {
    myModule.component('myComponent', () => {
        ...
    });
});
```

### Configuration

> Components styles can be applied by passing them via configuration ([learn more about module configuration](#TODO))

```js
{
    "myModule": {
        "component('myComponent')": {
            ...
        }
    }
}
```

##### Alternatively

```js
{
    "myModule": {
        "_myComponent": {
            ...
        }
    }
}
```

If your module's `scss` includes your component, you can pass just the component's name as a key: 

```scss
@include module('myModule') {
    @include component('myComponent');
}
```

```js
{
    "myModule": {
        "myComponent": {
            ...
        }
    }
}
```