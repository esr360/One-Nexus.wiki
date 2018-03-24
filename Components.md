One-Nexus modules follow the naming convention `module_component-modifier`, and are created using [Synergy](https://github.com/esr360/Synergy).

### React

```jsx
<Module name='myModule'>
    <Component name='myComponent'>...</Component>
</Module>
```

### HTML

```html
<div class="myModule">
    <div class="myModule_myComponent'>...</div>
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

```html
Synergy('myModule', myModule => {
    myModule.component('myComponent', () => {
        ...
    });
});
```

### Configuration

```json
{
    "myModule": {
        "component('myComponent')": {
            ...
        }
    }
}
```

```json
{
    "myModule": {
        "_myComponent": {
            ...
        }
    }
}
```

```json
{
    "myModule": {
        "myComponent": {
            ...
        }
    }
}
```