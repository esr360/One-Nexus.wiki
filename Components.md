One-Nexus modules follow the naming convention `module_component-modifier`, and are created using [Synergy](https://github.com/esr360/Synergy).

### HTML

```html
<div class="myModule">
    <div class="myModule_myComponent'>...</div>
</div>
```

### React

The `Component` React component is available in the global scope, and must be used within a `Module` component.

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

```scss
@include module('myModule') {
    @include component('myComponent') {
        ...
    }
}
```

### JavaScript

```js
Synergy('myModule', myModule => {
    myModule.component('myComponent', () => {
        ...
    });
});
```

### Configuration

```js
{
    "myModule": {
        "component('myComponent')": {
            ...
        }
    }
}
```

```js
{
    "myModule": {
        "_myComponent": {
            ...
        }
    }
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